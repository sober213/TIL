## Writing Check 

써보면 얼마나 모르는지, 모르는 개념으로 문제에 얼마나 안일하게 접근했는지 명확히 드러난다.

### 단일 연결 리스트
연결 리스트란 통상 배열과 달리 노드라는 단위로 구성된 집합체/ 단일 연결 리스트는 그 중 노드가 단방향으로만 이어지는 배열을 말함/ 노드는 Data + Next 필드로 구성된다. Data는 해당 노드의 값이고 Next는 다음 노드 자체를 표현 

```
set node1
node1 = node(2)
node1.data = 2 
node2 = node(5)
node2.data = 5
node.next = node2
node.next.data = 5
```

다음 노드가 없으면 next.data는 null값을 가진다.
만약 다음 노드와 연결하고 싶다면? node.next에 연결하고 싶은 노드 할당
연결을 끊고 싶다면? node.next의 값을 null로 변경하면 연결 해제(관계 사라짐?)
다만 node에 값을 넣는 것만으로는 시작, 종료 기준점이 잡히지 않아 탐색 등 연산이 곤란함
배열 첫 위치 노드를 head, 마지막 위치 노드를 tail로 지정해서 해결

예제
```
function SLL.delete(num)
  set node = SLL.head
  while node.(1) != (2):
    node = node.next
  node.next = node.(3)

```

단일 리스트 num(매개변수)값 일치 노드 삭제 함수 구현
node는 SLL의 head
node.(1) 이 (2) 와 다른 동안:(같아질 때 종료)
헤드 next.data값이 num일때 종료? 
next.next

### 이중 연결 리스트 
단일 연결 리스트와 달리 Next 말고도 Prev를 추가하여 양방향 이동이 가능하다. 어쨌건 일일이 탐색하는 건 변함이 없으므로 시간복잡도는 O(N)에서 변하지 않는다. 

예제
```
function DLL.insert_front(num):
  set new_node = node(num)
  new_node.next = DLL.head
  new_node.prev = (1)
...

```

이중 연결 리스트의 양방향 삽입/삭제 함수 완성
(1) null (맨 앞이니까)
(2) prev (head 뒤에 new_node)
헤드에 new_node를 할당하며 삽입 완료.

새 노드의 next는 null(맨 뒤)
새 노드의 앞은 (3) tail
tail의 뒤는 새 노드 
tail에 (4) new_node를 할당하며 삽입 완료.

head 다음 노드의 (5) prev 를 비워서 연결 끊기, head였던 것으로 만듦
head에 head.next를 할당하며 삭제 완료.

tail 앞의 다음 노드 연결 끊기 tail에 (6) prev를 할당하며 삭제 완료.

python에는 이중 연결 리스트를 다루는 내장함수가 없다. 클래스를 따로 만들어야 구현 가능하다.


