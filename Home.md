# Welcome to the pydoro 🍅 wiki!

## Developer Guide 😈
* [ ] Use `black .` to format the whole code base before committing.
* [ ] Ensure you test the changes manually. 
* [ ] Follow standard Python best practices. 

### How to change the tomato?
```python
from pprint import pprint
TOMATO = r"""
      "/'\/`\"         {task1}
    ".-"  "|/"  "-."       {task2}
   "/"          "\"      {task3}
  "'"   "pydoro"   "\"     {task4}
 ";"             "'"     {status}
 ";"             ";"     {time}
 ":"          "/"  "."
  "\"       ".'"  "/"      {count}
    "\" "____" ".'"        {sets}

"""

tokens = []
cur_token = ""
total = len(TOMATO)
index = 0
rs = {}
while index < total:
    c = TOMATO[index]
    if c == '"':
        if cur_token != "":
            tokens.append(('', cur_token))
        t = index + 1
        while t < total and TOMATO[t] != '"':
            t += 1
        cur_token = TOMATO[index + 1: t]
        tokens.append(('#00ff00', cur_token))
        cur_token = ""
        index = t
    elif c == "{":
        if cur_token != "":
            tokens.append(('', cur_token))
        t = index + 1
        while t < total and TOMATO[t] != '}':
            t += 1
        cur_token = TOMATO[index + 1: t]
        rs[cur_token] = len(tokens)
        tokens.append(('', cur_token))
        cur_token = ""
        index = t
    else:
        cur_token += c
        
    index += 1 
        
if cur_token != "":
    tokens.append(('', cur_token))
    
pprint(tokens)

print()

pprint(rs)
```