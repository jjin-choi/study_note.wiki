§ Advanced Counting Techniques
==============================

__1. Applications of recurrence relations (재귀식, 점화식)__
-----------------------------------------------------------

__1) modeling with recurrence relations__

  - example 1. Counting rabbits
    + Fibonacci sequence : f_n = f_(n-1) + f_(n+2)
  - example 2. Hanoi puzzle
    + The goal of the puzzle is to have all the disks on the second peg in order of size, with the largest on the bottom.
    + ∴ H_n = H_(n-1) + 1 + H_(n-1)
      * where H_(n-1) denotes the number of moves needed to solve with (n-1) disks.
    + ∴ H_n = 2^n - 1 and H_1 = 1
  - example 3. Counting bits strings of length n with no two consecutive 0
    + a_n denotes the number of bit strings of length n that don't have two consecutive 0.
    + 2 types (those that end in 1 / those that end in 0)
      * those that end in 1 → a_(n-1) with 1 added at the end
      * those that end in 0 → must have 1 as their (n-1)st bit → a_(n-2) with 10 added at the end
    + ∴ a_n = a_(n-1) + a_(n-2) for n ≥ 3 and a_1 = 2, a_2 = 3
    




ref : discrete mathmetics and its applications 