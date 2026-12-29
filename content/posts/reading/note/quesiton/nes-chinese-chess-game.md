---
title: "任天堂NES象棋游戏AI设计"
date: 2025-05-29T15:00:00+08:00
lastmod: 2026-12-29T22:47:45+08:00
draft: false
toc: true
categories: ["阅读/笔记/问题"]
tags: ["AI", "游戏"]
---

## 问题


早期任天堂nes棋类游戏有电脑选项，它们的硬件限制相当苛刻，程序员是如何实现简单难度、中等难度、高等难度的，采用什么算法，具体如何实现？


## 回答

在 NES/Famicom 上做中国象棋 AI，关键约束是 6502 兼容 CPU 的有限周期、很小的内建 RAM、卡带 ROM/RAM 容量和逐帧渲染。下面把“可核对的硬件事实”“可追溯到具体项目的搜索实现”和“本文用于说明的 Python 原型”分开。**截至 2026-12 核对**：不能假定所有 NES 象棋游戏都采用同一种算法或难度映射，准确结论需要具体 ROM/版本的反汇编和动态验证。

### 一、硬件限制与算法来源

- **CPU 与频率**：NTSC NES/Famicom 的 Ricoh 2A03（6502 内核）CPU 时钟约 **1.789773 MHz**，PAL 的 2A07 约 **1.662607 MHz**。不是“约 1.7 MHz 的统一值”，也没有现代分支预测/大缓存/硬件乘法器；乘除法往往需要软件例程。
- **内存**：CPU 内部只有 **2 KB RAM**，另有 PPU 内部 2 KB 名称表 VRAM、256 B OAM、调色板 RAM、APU 寄存器等；卡带可带 PRG-ROM/CHR-ROM 和可选 PRG-RAM。64 KB 是 CPU 的地址空间，不是可自由使用的 64 KB RAM。NESdev 的 [CPU 页面](https://www.nesdev.org/wiki/CPU) 与 [CPU 内存映射](https://www.nesdev.org/wiki/CPU_memory_map) 给出了频率、寻址和典型用途。
- **DMA 不是“后台 AI 协处理器”**：OAM DMA 把 CPU 页面数据拷到 PPU OAM 时，**CPU 会被暂停**（通常约 513/514 个 CPU 周期，取决于对齐）；它不是让 CPU 在拷贝时同时搜索棋步。AI 搜索需要程序自己按周期/时间预算切片，启动新搜索前保存状态，在下一次轮到电脑前完成或续算，不能依赖“渲染的同时自动计算”。见 [NESdev DMA](https://www.nesdev.org/wiki/DMA) 与 [PPU OAM](https://www.nesdev.org/wiki/PPU_OAM)。

可核对的社区案例是 **TXC 红白机中国象棋的 6502 逻辑还原项目**（[txc-chess-engine](https://github.com/eric-wen-dev-it/txc-chess-engine)）。README/验证记录说明：项目从 ROM 还原为 C11，包含合法走法、局面评估、迭代加深、Alpha-Beta；保留棋子身份、着法顺序、位置表、增量评估、主变化优先、杀手着法和选择性延伸。代码不是原作者源码，原卡带作者尚未确认；命令行接受深度 1–4，选择性延伸可到内部更深层。它记录了 100 个局面/257,400 次伪合法判断、210 组搜索最优着与评分、11 组边界测试，以及初始局面 depth 4 的 18,644 个搜索节点对照；这些是**指定样本的差分验证**，不能证明所有局面等价，也不是 NES 原机每秒节点数。README 还明确说其 14 局基准跑在现代电脑的 C 版本上，不能推算 NES 性能或可靠 Elo。没有具体 ROM 的进一步测量时，我们不引用“每秒一万局面”“历史启发提速 6–7 倍”这类数字。

### 二、规则编码与棋盘表示

1. **棋子状态数字化**  
   棋盘是 **9 列 × 10 行**，不是 8×8。常见做法是 10×9 的一维/二维数组，用带符号小整数表示棋子类型和红黑方（如 `+1/-1` 表示将帅车等，0 为空）；90 个格子在 6502 上可考虑半字节打包、位棋盘分多字操作或查表，但都要以实际 ROM 布局为准，不能假定它用了哪种。

2. **移动规则必须完整**
   马要查“别马腿”，象/相不能过河且要查“塞象眼”，士/仕和将/帅限九宫，炮走直线、吃子时恰隔一个炮架，兵/卒过河后才能横走，还有将帅不能照面（飞将）的约束。伪合法走法生成后再检查“走完不能让自己的将帅被将军”，这才是实际对局可用的合法着法；只检查棋子自身形状不够。

### 三、搜索算法与剪枝优化

1. **Minimax 与 Alpha-Beta**
   Minimax 让己方（MAX）选最高分、对方（MIN）选最低分；Alpha-Beta 维护当前节点可保证的下界 α 与上界 β，把不会影响祖先决策的分支剪掉。最坏时间复杂度仍是 `O(b^d)`，按层排序理想时可达约 `O(b^(d/2))`（Knuth–Moore 分析中的 best-case 级别），不是任何输入都保证；剪枝量高度依着法排序和评价函数。每步约 50 种走法、深度 4 的叶节点数约 `50^4`，但没有剪枝/置换表时完整搜索不现实。

2. **排序与迭代加深**
   迭代加深先搜浅层得到整步着法顺序，再逐层加深，时间紧时可用上一层的最优着兜底，并不要求固定搜满。主变化优先、杀手着法（同一层导致剪枝的着法）、历史启发式（按导致 cutoff 的次数计分）常联合使用；历史启发式的收益依局面和实现，不能保证固定倍数。置换表可复用相同局面的搜索结果，但 2 KB RAM 下表很小，需结合卡带 RAM/覆盖/分页成本；若局面键不完整会出现严重错误，不能只看“省时间”。

3. **静止搜索/延伸与将帅安全**
   如果深度到 0 就只看子力，会遇到“吃子只算一层、下一手被反吃”的水平线效应。实际引擎可能用吃子静止搜索、将军延伸、唯一应将延伸或选择性延伸；这些都是要单独验证的工程选择。任何搜索都应只生成合法着法，并在无合法着法时正确判断胜负。

### 四、评估函数设计

评估函数把局面映射为一个可比较的分数，通常是“红方视角”：红方为正，黑方为负，轮到 MIN 层时倾向压低分数。
1. **子力价值**：车、马、炮、士、象、兵/卒、将帅分别给值，子力差是基础；数值是启发式权重，不等于理论胜率。
2. **位置修正**：过河兵/卒和接近九宫的棋子可能更有威胁，但“将帅靠九宫中心更安全”不能一概而论，要看对方攻击、己方士象和将帅活动空间；用位置表应在合法局面上做回归测试。
3. **机动性与威胁**：可走步数、被攻击/保护关系、将军与被将军都会影响评估；把所有“同色相邻”误当保护会奖励棋子互相堵路。最好用真实攻击表/合法着法统计，并注意重复计算和评估成本，避免评估函数的计算量超过搜索本身。
4. **战术组合**：开局库、残局知识、杀法模式可加分或直接给着法，但模式必须覆盖合法边界；不能把“子力领先”直接等同于已看出必胜。评估只能引导搜索，胜负由合法着法和终止规则判定。

### 五、难度分级与策略调整

严格按 ROM 还原时，难度差异可能是搜索深度、时间片、选择性延伸、开局库、着法随机性/权重或提示功能不同；**没有该 ROM 的差分测试，就不能断言具体等级对应 3/4/5 层**。TXC 的命令行深度 1–4 是社区工具参数，不是已经确认的原版难度菜单映射。本文原型把 `difficulty` 映射到搜索深度，仅用于演示，不代表 NES 原作。

- 低难度可通过限制搜索深度/时间或使用更简单的评估来加快响应，但要避免搜索深度为 0、丢掉回合或随机送将；降低强度应通过有界的着法选择/评估差异实现，并允许可复现的对照。
- 高难度增加深度/时间，但要受帧预算约束；搜索必须有确定的时间/节点上限、可中断/续算状态和终止判断，否则玩家会感到卡顿。
- 开局库/残局表能省节点，但占据 ROM/RAM 且要按真实规则校验；“单车必胜士象全”等残局知识是具体规则/搜索结合的问题，不能笼统当作一个查表值。

### 六、硬件优化与实现技巧

1. **数据布局与位操作**
   棋盘 90 格超过 6502 单字节，可用多字节位图、每格一字节或并行数组；查表可代替昂贵乘除、预计算马/象目标。直线阻挡和炮架需要扫描，位运算只有经过实际指令计数才知道是否更快，并在 ROM 预算内。
2. **内存管理**  
   复用固定缓冲、搜索栈、着法列表和置换表，避免动态分配；6502 没有现代堆，溢出、覆盖、bank switching 都是正确性问题。循环队列/历史表要有大小上限，不能按现代 C 运行时假设可用内存。
3. **按帧协作与输入响应**
   CPU 与 PPU 必须同步：程序在 VBlank 更新 VRAM/OAM，不能在渲染期间随意写入 PPU 寄存器。AI 搜索可切成小任务，在帧间或限定周期内推进，并保持“玩家可取消/等待”的界面状态；DMA 仍会暂停 CPU，不能把它宣传成异步 AI。最坏情况下仍要有时间上限和降级策略。

### 七、TXC 还原案例与本文原型的边界

TXC 项目的公开记录提供了一个比“某款游戏可能如此”更可核对的案例：迭代加深 + Alpha-Beta、主变化优先、杀手着法、选择性延伸、增量评估，并用现代 C 程序和 py65 执行原始子程序做差分测试。但它是**社区还原**，不等同于拿到了原作者源码；README 里的测试数、深度范围和 14 局小样本都不能外推为 NES 原机性能、所有局面等价或 2026 年任何商业产品的通用实现。

因此，下文 Python 程序是**用于讲解搜索/评估/规则的教学原型**，不是上述 ROM 的复刻，也不声称运行在 NES 上。上一版把“每秒约 10,000 局面”等数字写成 NES 实测、用“异步 DMA”解释后台计算，并称深度 4 搜索“接近人类中级”，这些都没有证据，已删除或限定。下面给出可验证的修复：完整合法着法/将军判断、将帅照面、未将军时的困毙判负、无合法着法终止、评估符号和开局深度为 0 的 bug；并附上能在普通 Python 上运行的小测试。

### 八、总结
NES 象棋 AI 的核心是在严格周期/RAM/ROM 约束下组合合法着法生成、搜索排序、评估和界面时间管理。可靠的做法是先把规则与终止条件做对，再用可复现的节点/时间预算优化，并用差分或基准局面验证；不要把未核实的性能倍数、刻意模糊的“典型实现”或对个别项目的社区还原说成所有 NES 游戏的既成事实。

## 代码实现参考


重点：深度遍历（深度越深，认为智能越高）、剪枝（减少计算消耗）、分数计算（评估行为策略有效性）


### 核心逻辑

#### 核心功能：

- 棋盘表示：使用二维数组存储棋子位置，每个元素代表一个棋盘格
- 移动规则：为每种棋子实现了基本移动规则（如马走日、象走田）
- AI 决策：使用 Minimax 算法和 Alpha-Beta 剪枝计算最优移动
- 难度调整：通过设置搜索深度控制 AI 难度（1-5 级）
- 局面评估：基于棋子价值和简单位置修正评估当前局面

#### 设计思路：

- 搜索深度限制在 3-5 层以平衡计算量
- 使用 Alpha-Beta 剪枝减少不必要的计算
- 通过位置修正（如过河卒子加分）提升 AI 表现
- 开局阶段简化计算以保持响应速度

### 代码实现

```python
import time
import random
from typing import List, Tuple, Dict, Optional

# 棋子类型常量
EMPTY = 0
RED = 1
BLACK = -1
RED_KING = 1
RED_ADVISOR = 2
RED_ELEPHANT = 3
RED_HORSE = 4
RED_CHARIOT = 5
RED_CANNON = 6
RED_PAWN = 7
BLACK_KING = -1
BLACK_ADVISOR = -2
BLACK_ELEPHANT = -3
BLACK_HORSE = -4
BLACK_CHARIOT = -5
BLACK_CANNON = -6
BLACK_PAWN = -7

# 棋子价值（简化版）
PIECE_VALUES = {
    RED_KING: 10000,
    RED_ADVISOR: 200,
    RED_ELEPHANT: 200,
    RED_HORSE: 400,
    RED_CHARIOT: 900,
    RED_CANNON: 450,
    RED_PAWN: 100,
    BLACK_KING: -10000,
    BLACK_ADVISOR: -200,
    BLACK_ELEPHANT: -200,
    BLACK_HORSE: -400,
    BLACK_CHARIOT: -900,
    BLACK_CANNON: -450,
    BLACK_PAWN: -100,
    EMPTY: 0
}

# 棋盘大小
BOARD_ROWS = 10
BOARD_COLS = 9

RED_COLOR = "\033[1;31m"      # 红色加粗
BLACK_COLOR = "\033[1;34m"    # 蓝色加粗
BG_COLOR = "\033[47m"         # 白底（可换成\033[100m灰底或\033[43m黄底）
RESET_COLOR = "\033[0m"       # 恢复默认

class ChineseChess:
    def __init__(self):
        # 初始化棋盘
        self.board = [[EMPTY for _ in range(BOARD_COLS)] for _ in range(BOARD_ROWS)]
        self.initialize_board()
        self.current_player = RED  # 红方先行
        self.move_history = []
        self.search_depth = 3  # 默认搜索深度
        
    def initialize_board(self):
        # 初始化棋盘布局（简化版）
        # 黑方
        self.board[0][0] = BLACK_CHARIOT
        self.board[0][1] = BLACK_HORSE
        self.board[0][2] = BLACK_ELEPHANT
        self.board[0][3] = BLACK_ADVISOR
        self.board[0][4] = BLACK_KING
        self.board[0][5] = BLACK_ADVISOR
        self.board[0][6] = BLACK_ELEPHANT
        self.board[0][7] = BLACK_HORSE
        self.board[0][8] = BLACK_CHARIOT
        self.board[2][1] = BLACK_CANNON
        self.board[2][7] = BLACK_CANNON
        self.board[3][0] = BLACK_PAWN
        self.board[3][2] = BLACK_PAWN
        self.board[3][4] = BLACK_PAWN
        self.board[3][6] = BLACK_PAWN
        self.board[3][8] = BLACK_PAWN
        
        # 红方
        self.board[9][0] = RED_CHARIOT
        self.board[9][1] = RED_HORSE
        self.board[9][2] = RED_ELEPHANT
        self.board[9][3] = RED_ADVISOR
        self.board[9][4] = RED_KING
        self.board[9][5] = RED_ADVISOR
        self.board[9][6] = RED_ELEPHANT
        self.board[9][7] = RED_HORSE
        self.board[9][8] = RED_CHARIOT
        self.board[7][1] = RED_CANNON
        self.board[7][7] = RED_CANNON
        self.board[6][0] = RED_PAWN
        self.board[6][2] = RED_PAWN
        self.board[6][4] = RED_PAWN
        self.board[6][6] = RED_PAWN
        self.board[6][8] = RED_PAWN
    
    def is_in_palace(self, row, col, piece_type):
        # 判断是否在九宫格内
        if piece_type > 0:  # 红方
            return 7 <= row <= 9 and 3 <= col <= 5
        else:  # 黑方
            return 0 <= row <= 2 and 3 <= col <= 5
    
    def get_valid_moves(self, row, col):
        # 获取指定棋子的合法移动（简化版）
        piece = self.board[row][col]
        if piece == EMPTY:
            return []
            
        moves = []
        is_red = piece > 0
        
        # 根据棋子类型生成移动
        if abs(piece) == RED_KING:
            # 将/帅移动规则（九宫格内）
            directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]
            for dr, dc in directions:
                new_row, new_col = row + dr, col + dc
                if 0 <= new_row < BOARD_ROWS and 0 <= new_col < BOARD_COLS:
                    if self.is_in_palace(new_row, new_col, piece):
                        target = self.board[new_row][new_col]
                        if target == EMPTY or (target > 0) != is_red:
                            moves.append((new_row, new_col))
        
        elif abs(piece) == RED_ADVISOR:
            # 士/仕移动规则（九宫格斜线）
            directions = [(-1, -1), (-1, 1), (1, -1), (1, 1)]
            for dr, dc in directions:
                new_row, new_col = row + dr, col + dc
                if 0 <= new_row < BOARD_ROWS and 0 <= new_col < BOARD_COLS:
                    if self.is_in_palace(new_row, new_col, piece):
                        target = self.board[new_row][new_col]
                        if target == EMPTY or (target > 0) != is_red:
                            moves.append((new_row, new_col))
        
        elif abs(piece) == RED_ELEPHANT:
            # 象/相移动规则（田字格）
            directions = [(-2, -2), (-2, 2), (2, -2), (2, 2)]
            for dr, dc in directions:
                new_row, new_col = row + dr, col + dc
                if 0 <= new_row < BOARD_ROWS and 0 <= new_col < BOARD_COLS:
                    # 象不能过河
                    if (is_red and new_row >= 5) or (not is_red and new_row <= 4):
                        # 检查绊象腿
                        eye_row, eye_col = row + dr//2, col + dc//2
                        if self.board[eye_row][eye_col] == EMPTY:
                            target = self.board[new_row][new_col]
                            if target == EMPTY or (target > 0) != is_red:
                                moves.append((new_row, new_col))
        
        elif abs(piece) == RED_HORSE:
            # 马移动规则（日字格）
            directions = [
                (-2, -1, -1, 0), (-2, 1, -1, 0),
                (2, -1, 1, 0), (2, 1, 1, 0),
                (-1, -2, 0, -1), (-1, 2, 0, 1),
                (1, -2, 0, -1), (1, 2, 0, 1)
            ]
            for dr, dc, check_r, check_c in directions:
                new_row, new_col = row + dr, col + dc
                if 0 <= new_row < BOARD_ROWS and 0 <= new_col < BOARD_COLS:
                    # 检查绊马腿
                    check_row, check_col = row + check_r, col + check_c
                    if self.board[check_row][check_col] == EMPTY:
                        target = self.board[new_row][new_col]
                        if target == EMPTY or (target > 0) != is_red:
                            moves.append((new_row, new_col))
        
        elif abs(piece) == RED_CHARIOT:
            # 车移动规则（直线移动）
            directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]
            for dr, dc in directions:
                new_row, new_col = row + dr, col + dc
                while 0 <= new_row < BOARD_ROWS and 0 <= new_col < BOARD_COLS:
                    target = self.board[new_row][new_col]
                    if target == EMPTY:
                        moves.append((new_row, new_col))
                    elif (target > 0) != is_red:
                        moves.append((new_row, new_col))
                        break
                    else:
                        break
                    new_row += dr
                    new_col += dc
        
        elif abs(piece) == RED_CANNON:
            # 炮移动规则（直线移动，翻山吃子）
            directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]
            for dr, dc in directions:
                jumped = False
                new_row, new_col = row + dr, col + dc
                while 0 <= new_row < BOARD_ROWS and 0 <= new_col < BOARD_COLS:
                    target = self.board[new_row][new_col]
                    if target == EMPTY:
                        if not jumped:
                            moves.append((new_row, new_col))
                    else:
                        if not jumped:
                            jumped = True
                        else:
                            if (target > 0) != is_red:
                                moves.append((new_row, new_col))
                            break
                    new_row += dr
                    new_col += dc
        
        elif abs(piece) == RED_PAWN:
            # 卒/兵移动规则
            if is_red:
                directions = [(-1, 0)]  # 向前
                if row <= 4:  # 过河
                    directions.extend([(0, -1), (0, 1)])  # 可以左右移动
            else:
                directions = [(1, 0)]  # 向前
                if row >= 5:  # 过河
                    directions.extend([(0, -1), (0, 1)])  # 可以左右移动
            
            for dr, dc in directions:
                new_row, new_col = row + dr, col + dc
                if 0 <= new_row < BOARD_ROWS and 0 <= new_col < BOARD_COLS:
                    target = self.board[new_row][new_col]
                    if target == EMPTY or (target > 0) != is_red:
                        moves.append((new_row, new_col))
        
        return moves
    
    def evaluate_position(self):
        # 评估当前局面得分（简化版）
        score = 0
        for row in range(BOARD_ROWS):
            for col in range(BOARD_COLS):
                piece = self.board[row][col]
                score += PIECE_VALUES[piece]
                
                # 简单位置修正（例如过河的卒子加分）
                if piece == RED_PAWN and row <= 4:
                    score += 50  # 过河卒子威力大
                elif piece == BLACK_PAWN and row >= 5:
                    score -= 50
        
        return score
    
    def make_move(self, from_row, from_col, to_row, to_col):
        # 执行一步移动
        piece = self.board[from_row][from_col]
        captured = self.board[to_row][to_col]
        self.board[from_row][from_col] = EMPTY
        self.board[to_row][to_col] = piece
        self.move_history.append((from_row, from_col, to_row, to_col, captured))
        self.current_player = -self.current_player  # 切换玩家
        return captured
    
    def undo_move(self):
        # 撤销最后一步移动
        if not self.move_history:
            return
            
        from_row, from_col, to_row, to_col, captured = self.move_history.pop()
        piece = self.board[to_row][to_col]
        self.board[from_row][from_col] = piece
        self.board[to_row][to_col] = captured
        self.current_player = -self.current_player  # 切换回上一个玩家
    
    def is_game_over(self):
        # 检查游戏是否结束（一方将/帅被吃掉）
        red_king_exists = False
        black_king_exists = False
        
        for row in range(BOARD_ROWS):
            for col in range(BOARD_COLS):
                if self.board[row][col] == RED_KING:
                    red_king_exists = True
                elif self.board[row][col] == BLACK_KING:
                    black_king_exists = True
        
        return not red_king_exists or not black_king_exists

    def find_king(self, side):
        target = RED_KING if side == RED else BLACK_KING
        for row in range(BOARD_ROWS):
            for col in range(BOARD_COLS):
                if self.board[row][col] == target:
                    return row, col
        return None

    def kings_facing(self):
        """将帅同列且中间无子时，形成“照面”，走子后造成该局面非法。"""
        red = self.find_king(RED)
        black = self.find_king(BLACK)
        if red is None or black is None or red[1] != black[1]:
            return False
        lo, hi = sorted((red[0], black[0]))
        return all(self.board[row][red[1]] == EMPTY for row in range(lo + 1, hi))

    def square_attacked(self, row, col, by_red):
        """判断(row,col)是否被by_red伪合法着法攻击；将帅照面另行检查。"""
        for r in range(BOARD_ROWS):
            for c in range(BOARD_COLS):
                piece = self.board[r][c]
                if piece == EMPTY or (piece > 0) != by_red:
                    continue
                if (row, col) in self.get_valid_moves(r, c):
                    return True
        return False

    def is_in_check(self, side):
        king = self.find_king(side)
        if king is None:
            return True
        if self.kings_facing():
            return True
        return self.square_attacked(king[0], king[1], by_red=(side == BLACK))

    def is_legal_move(self, from_row, from_col, to_row, to_col, side):
        coords = (from_row, from_col, to_row, to_col)
        if any(not isinstance(v, int) for v in coords):
            return False
        if not (0 <= from_row < BOARD_ROWS and 0 <= to_row < BOARD_ROWS and
                0 <= from_col < BOARD_COLS and 0 <= to_col < BOARD_COLS):
            return False
        piece = self.board[from_row][from_col]
        if piece * side <= 0:
            return False
        if (to_row, to_col) not in self.get_valid_moves(from_row, from_col):
            return False
        # 试走-检查己方是否被将军-撤销；不依赖 minimax 的深度。
        self.make_move(from_row, from_col, to_row, to_col)
        legal = not self.is_in_check(side)
        self.undo_move()
        return legal
    def get_all_valid_moves(self, player):
        # 仅生成伪合法着法（形状/阻挡/吃子方），不含“走后不能送将”。
        moves = []
        for row in range(BOARD_ROWS):
            for col in range(BOARD_COLS):
                if self.board[row][col] * player > 0:  # 是当前玩家的棋子
                    valid_moves = self.get_valid_moves(row, col)
                    for to_row, to_col in valid_moves:
                        moves.append((row, col, to_row, to_col))
        return moves

    def get_all_legal_moves(self, player):
        return [move for move in self.get_all_valid_moves(player)
                if self.is_legal_move(*move, side=player)]
    
    def minimax(self, depth, maximizing_player, alpha, beta):
        MATE_SCORE = 100000.0
        # 将帅被吃（终局）优先于深度判断；合法着法下更常见的是无着可走。
        if self.is_game_over():
            return (-MATE_SCORE if self.find_king(RED) is None else MATE_SCORE), None
        if depth == 0:
            return self.evaluate_position(), None

        if maximizing_player:
            max_score = float('-inf')
            best_move = None
            moves = self.get_all_legal_moves(RED)
            if not moves:  # 中国象棋中无合法着法的一方（将死或困毙）负
                return -MATE_SCORE, None
            random.shuffle(moves)  # 同分变化；不是完备的着法排序
            
            for move in moves:
                from_row, from_col, to_row, to_col = move
                captured = self.make_move(from_row, from_col, to_row, to_col)
                score, _ = self.minimax(depth - 1, False, alpha, beta)
                self.undo_move()
                
                if score > max_score:
                    max_score = score
                    best_move = move
                
                alpha = max(alpha, score)
                if beta <= alpha:
                    break  # Beta剪枝
            
            return max_score, best_move
        else:
            min_score = float('inf')
            best_move = None
            moves = self.get_all_legal_moves(BLACK)
            if not moves:
                return MATE_SCORE, None
            random.shuffle(moves)
            
            for move in moves:
                from_row, from_col, to_row, to_col = move
                captured = self.make_move(from_row, from_col, to_row, to_col)
                score, _ = self.minimax(depth - 1, True, alpha, beta)
                self.undo_move()
                
                if score < min_score:
                    min_score = score
                    best_move = move
                
                beta = min(beta, score)
                if beta <= alpha:
                    break  # Alpha剪枝
            
            return min_score, best_move
    
    def get_computer_move(self):
        # 获取电脑的最佳移动
        start_time = time.time()
        
        # 始终至少搜 1 层；minimax 的 depth=0 只评估并返回 best_move=None，
        # 原实现开头“深度-1”会让难度 1/2 的电脑直接没有着法。
        depth = max(1, self.search_depth)
        
        if self.current_player == RED:
            _, best_move = self.minimax(depth, True, float('-inf'), float('inf'))
        else:
            _, best_move = self.minimax(depth, False, float('-inf'), float('inf'))
        
        end_time = time.time()
        print(f"AI思考时间: {end_time - start_time:.2f}秒")
        
        return best_move
    
    def set_difficulty(self, difficulty):
        # 设置AI难度（1-5）
        self.search_depth = min(max(difficulty, 1), 5)
        print(f"AI难度已设置为: {difficulty}")
    
    def print_board(self):
        # 打印棋盘（对齐优化版）
        col_labels = "  " + "  ".join(str(i) for i in range(BOARD_COLS))
        print(col_labels)
        print(" ---------------------------")
        for i, row in enumerate(self.board):
            line = f"{i}|"
            for cell in row:
                if cell == EMPTY:
                    line += f"{BG_COLOR}·  {RESET_COLOR}"
                elif cell == RED_KING:
                    line += f"{BG_COLOR}{RED_COLOR}帅 {RESET_COLOR}"
                elif cell == RED_ADVISOR:
                    line += f"{BG_COLOR}{RED_COLOR}仕 {RESET_COLOR}"
                elif cell == RED_ELEPHANT:
                    line += f"{BG_COLOR}{RED_COLOR}相 {RESET_COLOR}"
                elif cell == RED_HORSE:
                    line += f"{BG_COLOR}{RED_COLOR}马 {RESET_COLOR}"
                elif cell == RED_CHARIOT:
                    line += f"{BG_COLOR}{RED_COLOR}车 {RESET_COLOR}"
                elif cell == RED_CANNON:
                    line += f"{BG_COLOR}{RED_COLOR}炮 {RESET_COLOR}"
                elif cell == RED_PAWN:
                    line += f"{BG_COLOR}{RED_COLOR}兵 {RESET_COLOR}"
                elif cell == BLACK_KING:
                    line += f"{BG_COLOR}{BLACK_COLOR}將 {RESET_COLOR}"
                elif cell == BLACK_ADVISOR:
                    line += f"{BG_COLOR}{BLACK_COLOR}士 {RESET_COLOR}"
                elif cell == BLACK_ELEPHANT:
                    line += f"{BG_COLOR}{BLACK_COLOR}象 {RESET_COLOR}"
                elif cell == BLACK_HORSE:
                    line += f"{BG_COLOR}{BLACK_COLOR}馬 {RESET_COLOR}"
                elif cell == BLACK_CHARIOT:
                    line += f"{BG_COLOR}{BLACK_COLOR}車 {RESET_COLOR}"
                elif cell == BLACK_CANNON:
                    line += f"{BG_COLOR}{BLACK_COLOR}砲 {RESET_COLOR}"
                elif cell == BLACK_PAWN:
                    line += f"{BG_COLOR}{BLACK_COLOR}卒 {RESET_COLOR}"
            print(line)

# 游戏主循环
def play_game():
    game = ChineseChess()
    game.set_difficulty(3)  # 中等难度

    while True:
        # 比“将帅被吃”更早遇到的是将死/困毙：轮到走棋的一方没有合法着法。
        # 中国象棋中困毙也判负，不能把它当作无胜负而继续询问输入。
        if game.is_game_over() or not game.get_all_legal_moves(game.current_player):
            winner = "红方" if game.current_player == BLACK else "黑方"
            print(f"{winner}获胜！")
            break

        game.print_board()

        if game.current_player == RED:
            print("轮到红方（玩家）")
            while True:
                try:
                    from_row = int(input("请输入起始行 (0-9): "))
                    from_col = int(input("请输入起始列 (0-8): "))
                    to_row = int(input("请输入目标行 (0-9): "))
                    to_col = int(input("请输入目标列 (0-8): "))

                    if not (0 <= from_row < BOARD_ROWS and 0 <= to_row < BOARD_ROWS and
                            0 <= from_col < BOARD_COLS and 0 <= to_col < BOARD_COLS):
                        print("坐标超出范围")
                        continue
                    if game.board[from_row][from_col] <= 0:
                        print("请选择红方棋子")
                        continue

                    if not game.is_legal_move(from_row, from_col, to_row, to_col, RED):
                        print("无效的移动（含不能送将/照面）")
                        continue

                    game.make_move(from_row, from_col, to_row, to_col)
                    break
                except (ValueError, IndexError):
                    print("输入无效，请重新输入")
        else:
            print("轮到黑方（电脑）")
            best_move = game.get_computer_move()
            if best_move:
                from_row, from_col, to_row, to_col = best_move
                print(f"电脑移动: {from_row},{from_col} -> {to_row},{to_col}")
                game.make_move(from_row, from_col, to_row, to_col)
            else:
                print("电脑没有合法移动，游戏结束")
                break

    game.print_board()

if __name__ == "__main__":
    play_game()    

```


### 代码优化

#### 修正后的评估函数

原优化版有两个明确错误：

- 把“上下左右相邻的同色棋子”当成“被保护”，既不是实际攻击/保护关系，又会奖励互相堵路的摆放；还强制每枚棋子都参与，评估噪声和计算量都上升。
- 黑方将帅被相邻敌方棋子威胁时计算 `score -= -20`，实际变成 **+20**，与“红方为正、黑方为负”的评估符号相反。正确做法是统一用红方视角：红方被将军扣分，黑方被将军加分，且“被将军”要由完整攻击生成判断，不能只看相邻一格。

下面是修正的教学版评估：保留子力、过河兵/位置表和伪合法机动性，去掉错误的相邻保护分，用真实的 `is_in_check` 判断双方是否被将军。它仍未包含所有战术知识、残局库或重复局面判和，位置表也只是未经训练的手写权重；评估调用会生成攻击着法，nodes/s 比简化版低，真实引擎应缓存攻击/增量子力或做更高效的增量评估。

```python
PAWN_POSITION_BONUS = [
    [0, 0, 0, 0, 0, 0, 0, 0, 0],
    [5, 5, 5, 5, 10, 5, 5, 5, 5],
    [4, 4, 8, 8, 10, 8, 8, 4, 4],
    [3, 3, 6, 6, 10, 6, 6, 3, 3],
    [2, 2, 4, 4, 10, 4, 4, 2, 2],
    [0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0],
]

def evaluate_position(self):
    score = 0
    for row in range(BOARD_ROWS):
        for col in range(BOARD_COLS):
            piece = self.board[row][col]
            if piece == EMPTY:
                continue
            score += PIECE_VALUES[piece]
            if piece == RED_PAWN:
                if row <= 4:
                    score += 50
                score += PAWN_POSITION_BONUS[row][col]
            elif piece == BLACK_PAWN:
                if row >= 5:
                    score -= 50
                score -= PAWN_POSITION_BONUS[9 - row][col]

            # 机动性仍用伪合法着法，未计“走完是否被将军”；
            # 它只是特征，不应与完整搜索的胜负判断混淆。
            mobility = len(self.get_valid_moves(row, col))
            score += mobility if piece > 0 else -mobility

    # 红方为正、黑方为负：被将军的一方应受损。
    if self.is_in_check(RED):
        score -= 80
    if self.is_in_check(BLACK):
        score += 80
    return score
```

#### 可运行的自检测试

把上面两个代码块合并执行，或把评估函数放进类中。用临时脚本/交互式解释器跑下面的测试；`clear` 会清空棋盘以便精确控制单个规则。覆盖：初始合法着法数、开局低难度搜索、将帅照面/送将、将帅安全符号、无着可走的将死判定。

```python
def clear_board(game):
    game.board = [[EMPTY for _ in range(BOARD_COLS)] for _ in range(BOARD_ROWS)]
    game.move_history.clear()
    game.current_player = RED

def run_self_tests():
    # 评估函数在本文里是后加的顶层函数；在类上挂回，模拟粘贴进类后的效果。
    ChineseChess.evaluate_position = evaluate_position

    # 1) 初始局面按完整合法着法应为 44 步。
    g = ChineseChess()
    assert len(g.get_all_legal_moves(RED)) == 44, len(g.get_all_legal_moves(RED))
    assert set(g.get_valid_moves(9, 1)) == {(7, 0), (7, 2)}  # 马腿/象位阻挡

    # 2) 难度 1 在开局也必须返回一个合法着法（原实现深度会变成 0）。
    g = ChineseChess()
    g.set_difficulty(1)
    move = g.get_computer_move()
    assert move in g.get_all_legal_moves(RED), move

    # 3) 红车离开阻挡列后，将帅照面，着法非法。
    g = ChineseChess()
    clear_board(g)
    g.board[9][4] = RED_KING
    g.board[0][4] = BLACK_KING
    g.board[5][4] = RED_CHARIOT
    assert not g.is_legal_move(5, 4, 5, 3, RED)

    # 4) 送将非法，但沿原列继续挡车合法。
    g = ChineseChess()
    clear_board(g)
    g.board[9][4] = RED_KING
    g.board[0][3] = BLACK_KING
    g.board[0][4] = BLACK_CHARIOT
    g.board[5][4] = RED_CHARIOT
    assert not g.is_legal_move(5, 4, 5, 3, RED)  # 黑车直照红帅
    assert g.is_legal_move(5, 4, 4, 4, RED)

    # 5) 黑方被将军应对红方评估加分，而不是原符号 bug 的减分。
    g = ChineseChess()
    clear_board(g)
    g.board[9][4] = RED_KING
    g.board[0][4] = BLACK_KING
    g.board[5][0] = RED_CHARIOT
    safe = evaluate_position(g)
    g.board[5][0] = EMPTY
    g.board[5][4] = RED_CHARIOT  # 挡住将帅照面，同时将军黑方
    assert g.is_in_check(BLACK)
    assert evaluate_position(g) > safe

    # 6) 黑方无合法着法时应判负（将死/困毙），minimax 返回红胜终端分。
    g = ChineseChess()
    clear_board(g)
    g.board[9][4] = RED_KING
    g.board[5][4] = RED_PAWN       # 阻止将帅照面
    g.board[0][4] = BLACK_KING
    g.board[0][0] = RED_CHARIOT    # 横线将军并控(0,3)/(0,5)
    g.board[1][0] = RED_CHARIOT    # 控(1,3)/(1,4)/(1,5)
    g.current_player = BLACK
    assert g.get_all_legal_moves(BLACK) == []
    score, move = g.minimax(2, False, float("-inf"), float("inf"))
    assert score == 100000.0 and move is None, (score, move)

run_self_tests()
print("all self-tests passed")
```

这些测试证明的是上述教学实现的规则一致性，不是棋力或 NES 性能。实际对局仍需补充重复局面/长将规则、着法计时/异步搜索、置换表正确性、更多开局/残局回归和固定深度节点数统计；若做 ROM 还原，应以合法局面差分输出为准，不能只比较几个主变化着法。

### 核对来源与相关阅读

**截至 2026-12 核对**：[NESdev CPU](https://www.nesdev.org/wiki/CPU)、[CPU 内存映射](https://www.nesdev.org/wiki/CPU_memory_map)、[DMA](https://www.nesdev.org/wiki/DMA)、[PPU OAM](https://www.nesdev.org/wiki/PPU_OAM)、[世界象棋规则（WXF）](https://www.wxf-xiangqi.org/images/wxf-rules/2018_World_XiangQi_Rules_English2018.pdf)、[TXC Famicom 象棋引擎还原项目](https://github.com/eric-wen-dev-it/txc-chess-engine)。NESdev 页面可能对自动抓取返回 403，链接供浏览器核对；具体硬件/规则以所用地区和竞赛版本为准。

- [AI 应用评估与可观测性](/posts/reading/note/quesiton/ai-observability-evaluation/)
- [LLM Agent 工具调用机制](/posts/reading/note/quesiton/llm-agent-tool-calling/)
