§ Advanced Counting Techniques
==============================

__1. Applications of recurrence relations (재귀식, 점화식)__
-----------------------------------------------------------

__1) Modeling with recurrence relations__

 - example 1. Counting rabbits
   + Fibonacci sequence : f_n = f_(n-1) + f_(n+2)
 - example 2. Hanoi puzzle
   + The goal of the puzzle is to have all the disks on the second peg in order of size, with the largest on the bottom.    
   ∴ H_n = H_(n-1) + 1 + H_(n-1)

   + where H_(n-1) denotes the number of moves needed to solve with (n-1) disks.    
   ∴ H_n = 2^n - 1 and H_1 = 1

 - example 3. Counting bits strings of length n with no two consecutive 0
   + a_n denotes the number of bit strings of length n that don't have two consecutive 0.
   + 2 types (those that end in 1 / those that end in 0)
     * those that end in 1 → a_(n-1) with 1 added at the end
     * those that end in 0 → must have 1 as their (n-1)st bit → a_(n-2) with 10 added at the end 
   + a_1 = 2, a_2 = 3    
   ∴ a_n = a_(n-1) + a_(n-2) for n ≥ 3
    
__2) Algorithms and recurrence relations__

 - dynamic programming : when it recursively breaks down a problem into simpler overlapping sub-problems, and computes the solution using the solutions of the sub-problems.
 - example 
   + total n talks, where talk_j begins at time s_j, ends at time e_j, and w_j students
   + T(j) maximum # of total attendees for an optimal schedule from the first j talks.
     * sort the taks in order of increasing end time 
     * renumber the talks so that e_1 ≤ e_2 ≤ ... ≤ e_n
   + compatible if the times they are scheduled do not overlap
   + p(j) = i, for which e_i ≤ s_j, i < j (talk_j 가 시작하기 전에 끝나는 가장 늦은 talk_i)

 - solution
   + first, develop a key recurrence relation. 
     * case 1 ) talk_j belongs to the optimal schedule
     * case 2 ) talk_j doesn't belongs to the optimal schedule
   + case 1 
     * p(j)+1, ..., j-1 은 optimal schedule에 포함될 수 없음 (∵ not compatible with j)
     * optimal schedule은 1, ..., p(j) 로 구성되어진다.     
     ∴ T(j) = w_j + T(p(j))
   + case 2
     * optimal schedule from talks 1,...,j is the same as an optimal schedule from talks 1,...,j-1.     
     ∴ T(j) = T(j-1)
   + Combining case 1 and case 2     
   ∴ T(j) = max(w_j + T(p(j)), T(j-1))

 - algorithm
   + the algorithm is efficient by storing the value of each T(j) after we compute it.
   + __**memorization**__


__2. Solving Linear Recurrence Relations__
-------------------------------------------

__1) Introduction__

 - Definition 1. A linear homogeneous ( f(ax) = a^nf(x) ) recurrence relation of degree k with constant coefficients is a recurrence relation of the form (previous k terms of the sequence)     
 a_n = c_1 * a_(n-1) + c_2 * a_(n-2) + ... c_k * a_(n-k)
   * a_n = a_(n-5) : linear homogeneous recurrence relation of degree 5

 - Link: [homogeneous](https://tedder.tistory.com/104, "homogeneous")

__2) Solving linear homogeneous recurrence relations (LHRR) with constant coefficients__

 - First, solutions of the form a_n = r^n where r is a constant.  
   * r^n = c_1 * r^(n-1) + ... + c_k * r^(n-k)
   * divide by r^(n-k) 
   * r^k - c_1 * r^(k-1) _ ... - c_(k-1) * r - c_k = 0

 - Second, linear combination of two solutions of LHRR is also a solution. 

 - Theorem 1. Let c_1 and c_2 be real numbers. Suppose that r^2 - c_1 * r - c_2 = 0 has two distinct roots r_1 and r_2. Then the sequence {a_n} is a solution of the RR a_n = c_1 * a_(n-1) + c_2 * a_(n-2) ⇔ a_n = a_1 * (r_1)^n + a_2 * (r_2)^n where a_1 and a_2 are constants.



__3. Divide-and-Conquer Algorithms and Recurrence Relations__
-----------------------------------------------------------

__1) __

 - example


__4. Generating Functions__
-----------------------------------------------------------

__1)  __

 - example


__5. Inclusion-Exclusion__
-----------------------------------------------------------

__1) __

 - example


__6. Applications of Inclusion-Exclusion__
-----------------------------------------------------------

__1) __

 - example


ref : discrete mathematics and its applications 