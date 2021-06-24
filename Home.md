### main fn

1. validity_check_argv
- argv 각각 공백, 숫자, -, + 만 있는지 체크

2. split_argv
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
- 3. 