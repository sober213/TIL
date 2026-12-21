## Writing Check 

써보면 얼마나 모르는지, 모르는 개념으로 문제에 얼마나 안일하게 접근했는지 명확히 드러난다.

### 단일 연결 리스트
연결 리스트란? 통상 배열과 달리 노드로 구성된 집합체/ 단일 연결 리스트는 그 중 노드가 단방향으로만 이어지는 배열을 말함/ 노드는 Data + Next필드로 구성 Data는 해당 노드의 값이고 Next는 다음 노드의 값? 다음 노드 자체? 표현
```
set node1
node1 = node(2)
node1.data = 2 
node2 = node(5)
node2.data = 5
node.next = node2
node.next.data = 5
```
다음 노드가 없으면 next.data는 null
만약 다음 노드와 연결하고 싶다면? node.next에 연결하고 싶은 노드 할당
연결을 끊고 싶다면? node.next의 값을 null로 변경하면 연결 해제(관계 사라짐?)
다만 node에 값을 넣는 것만으로는 시작, 종료 기준점이 잡히지 않아 탐색 등 연산이 곤란함
배열 첫 위치 노드를 head, 마지막 위치 노드를 tail로 지정해서 해결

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
