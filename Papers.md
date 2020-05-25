[2020] Machine Learning-Guided Stimulus Generation for Functional Verification
===============================================================================

§ Abstract & Introduction 
-------------------------
 - In the previous work,

   * there lacks a systematic study
   * It was produced in the early years of ML (the recent progress in ML is missing)
 
 - Several issues that remain to be addressed
   * Coarse-grained or fine-grained ML application?
     + 이전에는 하나의 granularity level 에 대해서만 
     + 어느 granularity level 이 best 인지에 대해서는 unclear 
   * Stimulus pruning or constructive stimulus generation?
     + ML은 2가지 서로 다른 방식이 있는데, 이 둘을 비교한 것이 없다   
   * FSM (Finite State Machine) versus non-FSM? 
     + 이 둘을 구분하지 않고 사용하였음
   * Which ML engine to user? 
     + 어떤 ML이 가장 적합 할지에 대해서 논의가 부족하며 대부분 2012년 이전에 연구되어, 최신 ML 이 적용되지 않았음.

 - In our work, 
   * Coarse-grained
     + test-level optimization 
     + Ternary classification technique
     + Stimulus pruning vs. Stimulus generation 
   * Fine-grained
     + transaction-level optimization
     + For FSM, graph-based constructive transaction generation
     + For non-FSM, history effect
   * Leading-edge ML technology
     + Long Short Term Memory (LSTM) 
     + Random Forest (RF)
   * Overall, about 70% reduction in verification time  


§ ML-Guided stimulus generation
-------------------------------

__Coarse-grained test optimization__
 - Predict functional coverage of each non-simulated test
 - Utilize to prune tests that yield redundant coverage
 - Directing the stimulus towards the uncovered areas in the design

 - Phase 1. conventional test generation and simulation (ML model is trained)
   * Input of ML : Create the test-constraints table
   * Output of ML : coverage data from simulation output data (binary) 
     + 0 : uncovered
     + 1 : covered 
   * ML model is trained and validated in the background during the ongoing regression (until the training error falls below a threshold 𝜸)
  
 - Phase 2. 

§ Experiment setup

§ Conclusion

§ Goal
 


