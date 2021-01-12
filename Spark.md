Introduction to Spark
=====================
§ Why Distributed Computing?
 - Big data 
   * Volume : Since the size of our data is growing, we need larger data stores to store that data, and we need ways to run computation across those larger datasets.
   * Velocity : As we have more and more mechanisms that can produce data, it is arriving in data pipelines at a faster and faster rate.
   * Variety : This ranges from numeric and textual data to images and video streams.
   * Veracity : how much do we trust the data that we do have? Some data arriving in our systems might have missing values or it might otherwise be inaccurate. For instance, with user-generated data.

 - Aparche Spark : Original Story 
   * Fast, general-purpose system
   * distributes computation across a cluster of machines

 - Spark Architecture
   * One driver : Optimizes queries and Delegates task
   * One or many executors : Perform actual queries. More is not always faster
   * Slot and task : 
     + Slot : a unit of parallelism

 - Parallelism and Scalability 
   * Amdahl's Law of linear scalability : 주어진 작업을 병렬화해서 볼 수 있는 속도 향상의 양은 그 작업의 양을 병렬로 계산할 수 있는 함수 ? 
     + The amount of acceleration we would see from parallelizing a task is a function of what portion of the task can be completed in parallel.

 - When and where to use ? 
   * Scale out : if you have too much data to process on a single machine. 
   * Speed up : if your data can't fit on a single machine, you might benefit from speeding up your query by adding more computing resources.

§ Spark DataFrames  
 - Learning Objective : RDD 와 DataFrame API within Spark 의 차이점을 설명할 수 있음. 
   * Version Spark 1.3 - RDD API 의 상단에 더 많은 기능과 최적화를 제공하는 DataFrame API 를 도입했음.
   * RDD (Resilient Distributed Datasets) : 
     + Resilient (탄력적) : Fault-tolerant (내결함성)
     + 내결함성을 속성을 수행하는 방법은, DAG (Directed Acyclic Graph) 방향성 비순환 그래프
     + 데이터에 적용하는 일련의 transformation 이지만, you cannot change any of the transformations that came before you in this graph. (이전에 제공된 변환을 변경할 수 없는 비순환) 
     + Distributed dataset component : in which the data is distributed and stored across multiple nodes in your cluster. 
     + 클러스터의 여러 노드에 분산되고 저장되는 분산 데이터 집합 구성 요소
     + Computed across multiple notes
     + Results are aggregated by the driver
   * DataFrame API : RDD 속성의 대부분을 상속함. (resilient + distributed) + __metadata__
 - 


=============
§ 

 - 
   * 

 - 


§ 

