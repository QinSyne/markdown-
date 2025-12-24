# lab3_report

PB24081571 刘沁昕

## 实验内容及其目标

利用LC3汇编代码，求解一个小于$2^{32}$的数除以7的余数，使用GETC
连续输入0/1串最后以y作为哨兵字符，处理完成之后用OUT输出最后结果。

## 完整代码

```assembly
.ORIG x3000
      AND R2,R2,#0;0->R2
INPUT GETC;0/1/Y->R0
     
      AND R1,R1,#0
      LD R1,UY
      ADD R1,R0,R1
      BRz OUTPUT
      
      AND R1,R1,#0
      LD R1,UZERO
      ADD R0,R0,R1;R0=0/1
      ADD R2,R2,R2
      ADD R2,R2,R0;R2=R2*2+R0
      AND R1,R1,#0
      ADD R1,R2,#-7
      BRn INPUT
      ADD R2,R2,#-7
      BRnzp INPUT
      
OUTPUT LD R0,ZERO
       ADD R0,R2,R0;->ASCII 
       OUT
       HALT

UY .FILL #-121
UZERO .FILL #-48
ZERO .FILL #48
 .END
```

## 运行结果

![image-20251127205108246](/Users/qinxin/Library/Application Support/typora-user-images/image-20251127205108246.png)

在LC-3评测姬运行，所有测试点均通过

## 设计思路

使用递推求解关于7的余数

- 表达式可以表示为$(...(a_0\times2+a_1)\times2+a_2)\times2...)\times2+a_{31}$

  其中 $a_0$ ～ $a_{31}$表示连续输入的0或者1

- 由数论知识我们知道：
  - $(a_i*2+a_{i+1})\mod7\equiv 2*(a_i\mod 7)+（a_{i+1}\mod 7）$

- 可以定义一个res用来保存每一步余数（存在R2里面）
  - 于是可以用R2=R2*2+R0更新
  - 然后判断是否>7,是的话就减去7
  
- 最后输出res即可



## 调试过程中遇到的问题

- 忘记了ADD 的理解树位数只有五位，初次尝试ADD R0,R0,#-121,报错

- 初次尝试忘记了对输入的0和1进行从ASCII到数字的转换，导致出错

- 初次尝试忘记了对输出的res进行从数字到ASCII的转换，导致出错

- 不熟悉GETC和OUT的用法


##  收获

1. 大大提升了对汇编代码的编写能力

2. 对TRAP指令（GETC和OUT的用法）、分模块编写等技巧有了进一步的掌握。

   

