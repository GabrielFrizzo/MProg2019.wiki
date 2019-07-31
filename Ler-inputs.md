### Ler uma linha, contendo strings:
input:

`a b c`
```
foo, bar, baz = input().split()
print(bar) # b
```
### Ler uma linha, contendo inteiros:
input:

`1001 1002 1003`
```
foo, bar, baz = map(int, input().split())
print(foo, type(foo)) # 1001 <class 'int'>
```
### Ler múltiplas linhas:
input:
```
1001 1002 1003
1004 1005 1006
1007 1008 1009
```
```
while True:
    try:
        foo, bar, baz = map(int, input().split())
        print(foo+bar+baz) 
# 3006
# 3015
# 3024
    except EOFError:
        break
```