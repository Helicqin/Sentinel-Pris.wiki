## Class Interface
```python
class ESSearch:
    def __init__(index, doc_type="doc"):
       self.es = Elasticsearch()
       self.index = index   # index name
       self.doc_type = doc_type  # 暂时不用
    
    def search_xxx(self, params):
        # 实现各种查询功能
```
## 单字段查询
1. 查询dialog_id，返回所有字段信息：
```python
def search_dialog_by_dialog_id(self, dialog_id):
    """dialog_id : str
    return : {字段名:字段内容}
    """
```

2. 查询call_id，返回所有字段信息：
```python
def search_dialog_by_call_id(self, call_id):
    """call_id : str
    return : [{字段名:字段内容}]
    """
```

3. 查询session_id，返回所有字段信息：
```python
def search_dialog_by_session_id(self, session_id):
    """session_id : str
    return : [{字段名:字段内容}]
    """
```

4. 查询topic，返回字段信息：
```python
def search_dialog_by_topic(self, topic):
    """topic : str
    return : [{"dialog_id":str, "transcripts", str}]
    """
```

5. 查询silence_total 和silence_max，返回字段信息：
```python
def search_dialog_by_silence(self, silence_total=None, silence_max=None):
    """返回大于silence_total或者silence_max的信息
    silence_total,silence_max : float  
    return : [{"dialog_id":str, "transcripts", str, "silence_total":float, "silence_max":float}]
    """
```

6. 查询interrupt，返回字段信息： # TODO hold 先解决db
```python
def search_dialog_by_silence(self, interrupt=True):
    """返回有打断的对话信息
    silence_total,silence_max : float  
    return : [{"dialog_id":str, "transcripts", str, "silence_total":float, "silence_max":float}]
    """
```