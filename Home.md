# push_swap
- 요약
1. list는 최초 정렬해야할 전체 요소이다.
2. stack_a에는 정렬해야 할 수와 각 수들의 정렬된 상태가 인덱스로 저장되어있다.
3. stack_a의 값을 5분할 하여 stack_b에 저장한다.
4. stack_a에 남은 값을 정렬한다.
5. stack_b에서 stack_a로 list의 1/5 개를 가져온다.
6. 4-5 과정을 4회 반복하여 stack_b에 남은것이 없을 때 stack_a는 정렬된다.
- 기본 100개에서 위와같이 작동한다.
7. 만약 5분할 한 stack_a에 50개 이상 요소가 남아있다면 해당 stack_a도 5분할 하여 stack_b의 최상위에 쌓인다.
8. 해당 요소의 1/5을 가져오며 정렬하는 것을 반복한다.
- div_list 함수가 stack_a를 5등분 하는 함수이다.
- repeat_push_swap 함수가 분할된 것을 정렬하며 stack_b에서 값을 가져오며 div_list를 반복해 최종 정렬 된다.
- 만약 최초 stack_a의 요소가 100개 이하라면 div_list는 한번 또는 수행하지 않고 std_sort 를 수행 해 정렬한다.

## 1. validity_check_argv
- argv 각각 공백, 숫자, -, + 만 있는지 체크
- - -
## 2. split_argv
- argv를 순회하면서
- 1. validity_check_nbr
- - 해당 argv가 _'-'/'+'_nbr_ 의 순서로 이루어져 있는지 체크
- - atoi 체크하는것과 비슷함
- - "   -5" OK
- - "   +5" OK
- - "  5  " OK
- - "  5 4" OK
- - "1 5 -" KO
- - "  --5" KO
- 2. custom_atoi 호출
- - `if (argv[i][j - 1] == ' ') break;`인 이유
- - - argv[1] == "1 2 3 4 5 " 인 경우
- - - nbr = 1, nbr = 2, nbr = 3, nbr = 4, nbr = 5이고
- - - argv[i][j] == ' ' 이고, '\0'이 아니므로 j값이 증가하는데
- - - custom_atoi 에서 공백을 넘기고 '+', '-', 숫자가 없으므로 0을 리턴하고 if 조건으로 바로 이전 문자가 공백이므로 해당 argv 처리를 멈춤
- - - '-', '+' 문자가 올 경우 다음 문자에 
- - - 공백, -, +, 숫자 외에는 validity_check_argv/nbr 에서 이미 확인 했으므로 안봐도 됨
- - single_linked_list 를 호출하고 list에 nbr 값을 주면서 단일 연결리스트를 만든다.
- - `if (|| || (argv[i][j] != ' ' && argv[i][j] != '\0')) return (0);` 인 이유
- - - custom_atoi 로 nbr 처리 이후 문자가 공백이나 null 이 아니라면 가능한 문자는 숫자 또는 '-', '+' 기호 인데
- - - 만약 숫자라면 custom_atoi에서 함께 숫자로 처리 되어야 하므로 존재하는 문자는 '-' 또는 '+' 문자이다.
- - - 숫자이후 공백이 아닌 다른 문자가 이어서 존재 하면 정확한 숫자로 인식할 수 없다고 판단하여 에러 처리 하였다. 최대한 checker를 기준으로 코드를 작성함.
- - -
## 3. dup_check_numbers
- argv를 순회하며 만들어진 nbr 리스트에서 중복이 있는지 확인하는 코드
- nbr 리스트에서 만약 중복수가 존재 한다면 이 단계에서 에러를 출력하고 만들어진 리스트는 free 한다.
- 확인 방법은 버블 정렬과 비슷한 방식으로 확인한다.
- 처음 수와 바로 다음 수 부터 마지막 수 까지를 비교하면서 마지막 - 1 요소까지 비교를 한다.
- - -
## 4. 원형 연결리스트 만들기, pre_sort로 해당 값들에 인덱스를 붙이기
```c
if (validity_check_argv(argv) == 1 && split_argv(argv, &list) == 1 && dup_check_numbers(list) == 1)
```
- 조건을 통과한 argv와 list는 옳바른 argv와 해당 값들로 만들어진 list가 생성되어있다.
- 1. circle_linked_list
- 생성된 list로 원형 연결리스트를 만든다.
- 2. `if (a_len != list_len) error_fn(list, stack_a);` 인 이유
- - a_len은 stack_a의 길이, list_len은 list의 길이이다.
- - 두 리스트의 길이가 다르다는 것은 stack_a가 잘못 만들어진 경우이므로 에러처리를 한다.
- 3. pre_sort
- pre_sort 함수로 list를 정렬시킨 후 정렬된 값들과 stack_a의 값을 비교하며 stack_a 에 인덱스를 추가한다.
- list를 정렬하는 방법에는 선택정렬을 사용하였다.
- 정렬된 list와 stack_a의 인덱스 추가는 list의 마지막 요소를 가리킬 때 까지 stack_a를 순회하면서 값이 같은 곳에 `stack_a->sort_index`에 순번을 저장함.
- - -
## 5. push_swap 요구사항이 적용된 정렬 시작.
- 정렬상태의 인덱스값을 가진 stack_a 를 가지고 push_swap을 시작한다.
- 1. check_sort
- - 현재 stack_a의 정렬상태를 보고 정렬되어 있다면 종료한다.
```c
if (length_of_clist(*stack_a) >= 100)
		push_swap_count += div_list(stack_a, &stack_b, &stack_b_end, (ori_list_len / 5));
```
만약 stack_a의 길이가 100 보다 크거나 같다면, div_list 함수를 처음 호출한다.
- 2. div_list
- div_list 함수는 처음 stack_a의 길이를 보고 100 이상이라면 stack_a의 요소를 5분할 하여 stack_b에 저장한다.
- 