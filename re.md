Essa biblioteca usa Expressoes Regulares, importante conhecer.
[Link para aprender](https://regexr.com/)

```
import re
```
### findall: encontra todos os matches
```
obj = re.compile('[a-zA-Z]+')
result = obj.findall('quick+brown lazy1fox')

print(result) # ['quick', 'brown', 'lazy', 'fox']
```
### search: encontra apenas um match, e o separa pelos grupos da expressão
```
obj = re.compile('(\d+)([a-z]+)')
result = obj.search('foo123bar')

print(result.groups()) # ('123', 'bar')
print(result.group(2)) # ('bar')
print(result.group(0)) # ('123bar')
```
O resultado pode ser usado como condicional, já que o método search retorna None quando não encontra match
```
obj = re.compile('\d+')
result = obj.search('not a match')

print('Encontrado') if result else print('Nao encontrado') # Nao encontrado
```