## Introduction to DNC(Differentiable Neural Computer)
- [1] [DeepMind blog post](https://deepmind.com/blog/differentiable-neural-computers/)
- [2] [paper in Nature](https://www.dropbox.com/s/0a40xi702grx3dq/2016-graves.pdf)
- [3] [discussion in Hackers News](https://news.ycombinator.com/item?id=12694779)
- [4] [discussion in Reddit](https://www.reddit.com/r/MachineLearning/comments/575c7l/research_hybrid_computing_using_a_neural_network/)
- news report
  - [5] [newscientist](https://www.newscientist.com/article/2108934-deepminds-ai-has-learned-to-navigate-the-tube-using-memory/)
  - [6] [motherboard](http://motherboard.vice.com/read/deepmind-invented-a-computer-that-learns-how-to-use-its-own-memory-ai)
  - [7] [wired](http://www.wired.co.uk/article/deepmind-ai-tube-london-underground)
  - [8] [theregister](http://m.theregister.co.uk/2016/10/13/google_deepmind_model_learns_the_tube_map_to_find_best_route/)

## Comparison to normal computer and neural net
- normal computer
  - GPU
    - static operations
  - RAM
    - read information, write new information, treat variables
    - unique address to access a momory content
- neural net
  - computational and memory resources mixed in weights and activity
  - differentiable CPU(operation can be trained by gradient descent)
  - drawbacks
    - `good at learning but not so good at storing data`
    - `You can't give normal neural networks a piece of information and let them keep it indefinitely in their internal state – at some point it will be overwritten and they will essentially forget it`

## What is supposed to do?
- neural net with external memory matrix
- `Like a conventional computer, it can use its memory to represent and manipulate complex data structures, but, like a neural network, it can learn to do so from data`

## Similar Framework
- End-to-End Memory Network
  - [paper](https://arxiv.org/pdf/1503.08895v5.pdf)
- Neural Turing Machine
  - [paper](https://arxiv.org/pdf/1410.5401v1.pdf)
  - presentations
    - [1](http://www.slideshare.net/yuzurukato/neural-turing-machines-43179669)
    - [2](http://www.robots.ox.ac.uk/~tvg/publications/talks/NeuralTuringMachines.pdf)  
  - implementations
    - [NTM-Lasagne](https://github.com/snipsco/ntm-lasagne) 
    - [NTM-tensorflow](https://github.com/carpedm20/NTM-tensorflow)
 ```
 true output :
        #
  #   #  #
  ###   #
   # ###
   ##### #
  # #### #
   ## # #
  ###   #
  # ####
  # #  #
 predicted output :
        #
  #   #  #
  ###   #
   # ###
   ##### #
  # #### #
   ## # #
  ###   #
  # ####
  # #  #
 Loss : 0.000003
 ```
  - technical review
    - [Snips](https://medium.com/snips-ai/ntm-lasagne-a-library-for-neural-turing-machines-in-lasagne-2cdce6837315#.99ivz8lq9)
    - [MIT](https://www.technologyreview.com/s/532156/googles-secretive-deepmind-startup-unveils-a-neural-turing-machine/) 

## NTM
- briefs
  - `The Neural Turing Machine learns like a conventional neural network using the inputs it receives from the external world but it also learns how to store this information and when to retrieve it`

  ![ntm](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm.png)
  ![ntm-addressing](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm-addressing.png)

- [summary of NTM by distill.pub](http://distill.pub/2016/augmented-rnns/)
- controller network : LSTM (or FNN)

![ntm-lstm](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm-lstm.png)

- controller outputs : key vector, key strength, interpolation gate, shift weighting, sharpening weight

![ntm-interface-vector](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm-interface-vector.png)

- addressing mechanism
  - content addressing

  ![ntm-content-addressing](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm-content-addressing.png)

  - interpolation

  ![ntm-interpolation](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm-interpolation.png)

  - convolutional shift

  ![ntm-shift](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm-shift.png)

  - sharpening

  ![ntm-sharpen](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm-sharpen.png)

- training and test simulation
  - [training video](https://thumbs.gfycat.com/WelllitInferiorAndeancondor-mobile.mp4)
  ![ntm-train](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm-train.png)
  
  - [test video](https://thumbs.gfycat.com/CarefulSecondaryHorsemouse-mobile.mp4)
  ![ntm-test](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm-test.png)

  - eventually, NTM has been learned the pseudocode
  ![ntm-pseudocode](https://raw.githubusercontent.com/dsindex/blog/master/images/ntm-pseudocode.png)

## DNC

![DNC](https://raw.githubusercontent.com/dsindex/blog/master/images/DNC.png)

### briefs
- controller network(differentiable CPU)
  - `A controller is responsible for taking input in, reading from and writing to memory, and producing output that can be interpreted as an answer.`
- external memory matrix
  - `The memory is a set of locations that can each store a vector of information`
  - selectively written and read(random access)
  - iterative modification
  - M : size N x W
  - usage vector : size N
- read-write head
  - R read keys : real number, R
  - R read weight vector : size N, R
  - R read vector : size W, R
  - R read mode : [F,C,B], R -> [forward, content lookup, backward]
  - write key : real number, 1
  - write weight vector : size N, 1
  - write vector : size W, 1
  - erase vector : size W, 1
- differential attention mechanism
  - content lookup
    - controller가 출력하는 read keys, write key를 가지고 모든 location과 유사도를 계산해서 read weight vector, write weight vector를 계산
    - 실제 데이터를 읽는 것은 read weight vector를 이용한다. read key가 R개라면 R개의 read weight vector가 생길 것이다. 개별 read weight vecotr에 대해서, memory M과 weighted summation하면 read vector가 생긴다. 즉, R개의 read vector가 얻어진다.  
    - 데이터를 쓰는 것은 1개의 write weight vector, erase vector, write vector를 사용한다. 
      - 이에 따라서, M을 업데이트한다. 
    - memory M에 데이터를 읽는 것과 쓰는 것은 학습된 weight에 의해 제어된다고 할 수 있다.     
  - temporal links
    - `As well as writing, the controller can read from multiple locations in memory. Memory can be searched based on the content of each location, or the associative temporal links can be followed forward and backward to recall information written in sequence or in reverse.`
      - forward, backward link를 따라가면서 시간순서 혹은 역순으로 저장된 데이터까지 읽을 수 있음. 
    - memory location이 쓰여진 순서를 알 수 있다.
    - j -> i, L[i,j] = 1
    - enable sequential retrieval input sequences
  - memory allocation
    - usage vector 
    - provide the write head with unused locations
- similarity to our brain
  - memory modification : 인간의 장기기억을 담당하는 해마(hippocampus)
  - temporal links : 절차기억(단기기억과 절차기억은 해마가 담당하지 않는다.)
  - usage-based memory allocation and sparse weightings : representation sparsity를 늘려서 기억용량을 확대하는 해마치아이랑(hippocampal dentate gyrus)

### controller networks
- description
  - `A controller can perform several operations on memory. At every tick of a clock, it chooses whether to write to memory or not. If it chooses to write, it can choose to store information at a new, unused location or at a location that already contains information the controller is searching for. This allows the controller to update what is stored at a location. If all the locations in memory are used up, the controller can decide to free locations, much like how a computer can reallocate memory that is no longer needed. When the controller does write, it sends a vector of information to the chosen location in memory. Every time information is written, the locations are connected by links of association, which represent the order in which information was stored.`
- deep LSTM을 사용
- input vector는 read vector들과 concatenation
  - X(t) = [x(t); r(1); ..; r(R)], 여기서 r은 이전 memory 상태를 읽은 read vector
- 최종 output vector도 read vector들과 곱한 수치가 더해진다.
  - v(t) = W(y)[h(1); ..; h(L)], 여기서 h는 각 layer의 hidden vector
  - y(t) = v(t) + W(r)[r(1); ..; r(R)], 여기서 r은 현재 memory 상태를 읽은 read vector
- interface vector
  - (W×R)+3W+5R+3
  - W(I)[h(1); ..; h(L)], W(I)는 interface matrix
  - R read keys(WxR), R read strengths(R), write key(W), write strength(1), erase vector(W), write vector(W), R free gates(R), allocation gate(1), write gate(1), R read modes(R)
    - 이런 식으로 나눠서 영역별 의미를 가진다.
    - '2R'은 어디에 있는가??

### read and write to memory and memory addressing
- controller가 출력하는 `interface vector`가 read-write head에 전달된다.
- read
  - interface vector에서 'R read keys', 'R read strengths', 'R read modes'를 읽는다.
  - 개별 'read key, read strength'를 가지고 `content-based addressing`

  ![content-based-addressing](https://raw.githubusercontent.com/dsindex/blog/master/images/content-based-addressing.png)

  - 일단, 'read key'와 각각의 memory location content에 대한 cosine similarity를 계산하고 이것에 read strength를 곱한다.
  - 이걸 vector로 만들면 size N의 read weight vector가 만들어진다.
  - R개에 대해서 모두 수행하면, R개의 read weight vector가 만들어진다.
  - 이제 R개의 read weight vector(size N)를 가지고 R개의 read vector(size W)를 얻는다.
  
  ![read-vector](https://raw.githubusercontent.com/dsindex/blog/master/images/read-vector.png)

  - 결국, N개의 memory location content와 read weight vector의 matrix multiplication을 해서 size W인 read vector를 얻는 셈이다.
  - 이렇게 얻는 R개의 read vector는 다시 controller network으로 들어가게 된다.

- write
  - interface vector에서 'write key' ,'write strength', 'write vector', 'erase vector'를 읽는다.
  - 'write key, write strength'를 가지고 content-based addressing을 수행해서 1개의 write weight vector를 얻는다.
  - 이제 'write weight vector', 'write vector', 'erase vector'를 가지고 memory content update를 수행(write)

  ![write-operation](https://raw.githubusercontent.com/dsindex/blog/master/images/write-operation.png)

- dynamic memory allocation
  - interface vector에서 'R free gates'를 읽는다.(per read head)
  - 실수인 free gate 값은 가장 최근에 읽은 location을 free할지 말지 결정한다.
  - 'R free gates', 'R read weight vector'를 가지고 'retention vector'를 만든다.
  
  ![retention-vector](https://raw.githubusercontent.com/dsindex/blog/master/images/retention-vector.png)
  
  - retention vecotr의 특정 위치에 있는 값이 1에 가까울수록 해당 location은 유지된다. 1에 가깝다는 것은 free gate 값과 read weight 값의 곱이 0에 가깝다는 말이다. 즉, free gate 값이 0에 가깝거나 거의 읽히지 않아서 read weight가 0에 가까운 경우다.
  - 'write weight vector', 'retention vector', 이전 시간의 'usage vector'를 가지고 usage vector를 업데이트한다.

  ![usage-vector](https://raw.githubusercontent.com/dsindex/blog/master/images/usage-vector.png)  

  - 'free list'는 usage vector의 index를 값의 오름차순으로 정렬한 리스트이다. 따라서, free list의 첫번째 원소는 가장 usage가 낮은 location이다. 즉, `least used location`. 

  - 'usage vector', 'free list'를 가지고 `allocation weight vector`를 계산한다. 이 vecotr가 바로 새롭게 데이터를 쓸 위치를 결정해준다고 할 수 있다.

  ![allocation-weighting](https://raw.githubusercontent.com/dsindex/blog/master/images/allocation-weighting.png)

  - usage 값이 1에 가까울수록 allocation weight가 0에 가까워진다. 만약, 모든 usage 값이 1이면 allocation weight vector 값은 0이어서 더이상 write를 할 수 없다. 이런 경우는 'least used location'을 free해야한다는 의미. 
  - read, write operation에서도 눈치챘겠지만 normal computer에서 memory를 할당하는 것처럼 특정 memory block을 리턴하는 의미가 아니다. 일종의 soft allocation이라고 해야할까? allocation weight vector를 통해서 memory에 데이터를 쓸 위치를 확률적으로 할당한다고 봐야한다.  

- write weighting
  - 앞서 'write'에 대해서 설명할 때, 'write weight vector'를 언급했었다. 하지만 사실 이것은 'write content weight vector'이고, 여기에 약간의 연산을 더 해야 실제 'write weight vector'가 얻어진다. 
  - write content weight vector와 allocation weight vector, write gate를 사용해서 interpolation하면 'write weight vector' 

  ![write-weight-vector](https://raw.githubusercontent.com/dsindex/blog/master/images/write-weight-vector.png)

- temporal memory linkage


### experiments

#### traversal the London underground

![traversal-london](https://raw.githubusercontent.com/dsindex/blog/master/images/traversal_london.png)

### Etc
- `The information is stored in a memory matrix, and is operated on by read and write functions. The interaction between the read and write functions with the memory gives the DNC an associative memory. Data going into the neural network is read and the information can be stored by writing it to a location in the memory matrix. How the DNC reads and writes memory to get right output. All the information written to the memory matrix is assigned a weighting to see how related it is to other strands of information stored in other locations, which gives a handy way for the machine to remember the order in which the information was stored. This associative nature allows the neural network to find the right information to read so it can produce the answer or output information. Since the DNC also remembers where it has stored information, it can write new information to locations that are free or rewrite over memory that is no longer required. The system can then retain the information it has learned, and doesn’t need to be retrained if developers want to add more space to the memory matrix.`

- [math definitions and equations](http://www.nature.com/nature/journal/vaop/ncurrent/extref/nature20101-s1.pdf)
