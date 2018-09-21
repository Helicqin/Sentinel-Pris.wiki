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
## 单字段查询                      #等待db
1. 查询dialog_id，返回所有字段信息：
```python
def search_dialog_by_dialog_id(self, dialog_id):
    """dialog_id : str
    return : {字段名:字段内容}
    """
```

2. 查询call_id，返回所有字段信息：           #DONE
```python
def search_dialog_by_call_id(self, call_id):
    """call_id : str
    return : [{字段名:字段内容}]
    """
```

3. 查询session_id，返回所有字段信息：               #DONE
```python
def search_dialog_by_session_id(self, session_id):
    """session_id : str
    return : [{字段名:字段内容}]
    """
```

4. 查询topic，返回字段信息：                        #等待db
```python
def search_dialog_by_topic(self, topic):
    """topic : str
    return : [{"dialog_id":str, "transcripts", str, "topic": topic}]
    """
```

5. 查询silence_total 和silence_max，返回字段信息：              #等待db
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
    interrupt : bool  
    return : [{"dialog_id":str, "transcripts", str, "interrupt_status":float, "interruption": db字段内容}]
    """
```

7. 查询emotion，返回字段信息： # TODO hold 先解决db
```python
def search_dialog_by_emotion(self, emotion="负向"):
    """返回有打断的对话信息
    emotion : 负向 str  
    return : [{"dialog_id":str, "transcripts", str, "emotion":emotion}]
    """
```

8. 查询text_analyzer的结果（注意可能有多个，数量不固定），返回字段信息： # TODO hold 先解决db
```python
# db 字段存储的格式为：{"辱骂": {具体匹配结果}}  如果某个分析器没有匹配到任何结果，那么db里面不会存储这个分析器
def search_dialog_by_text_analyzer(self, text_analyzer="辱骂"):
    """返回某个文本分析器的结果
    text_analyzer : 文本分析器的名字 str  
    return : [{"dialog_id":str, "transcripts", str, "text_analyzer":该文本分析器的字段结果}]
    """
```

9. 查询话术分析器的结果，返回字段信息： # TODO hold 先解决db
```python
# db 会有一个字段conv_pattern_analyzer_flag来存储bool信息
def search_dialog_by_conv_pattern_analyzer(self, conv_pattern_analyzer=bool):
    """返回输出满足所有节点（True）或者有一个或多个不满足（False）的语音
    conv_pattern_analyzer : bool
    return : [{"dialog_id":str, "transcripts", str, "conv_pattern_analyzer":字段结果, "conv_pattern_analyzer_flag": bool}]
    """
```
10.按时间范围查询，返回字段信息：       #DONE
```python
    def search_dialog_by_time_range(timestart,timeend):
        """
        Description: 返回符合时间要求的索引内容
        Params: timestart,timeend:<string>  例:'2018-09-15 01:01:01'
        Return:  [{字段名:字段内容}]
        """
```


## 文本内容模糊搜索
1. 单句话模糊搜索                          #DONE
```python
def search_dialog_by_text_1(self, sentence="", mode="fuzzy")
    """
    返回模糊匹配到的对话以及高亮部分以及dialog_id  
    """
```

2. 单句话精准搜索                           #DONE
```python
def search_dialog_by_text_2(self, sentence="", mode="accurate")
    """
    返回模糊匹配到的对话以及高亮部分以及dialog_id     
    """
```

3. 多句话模糊搜索（and,or）             #DONE
```python
def search_dialog_by_text_3(self, sentence=[str], logic="and", mode="fuzzy")
    """
    返回模糊匹配到的对话以及高亮部分以及dialog_id 
    sentence: [str]
    logic:and, or
    mode: fuzzy
    """
```

4. 多句话精准搜索（and,or）           #DONE
```python
def search_dialog_by_text_4(self, sentence=[str], logic="and", mode="accurate")
    """
    返回模糊匹配到的对话以及高亮部分以及dialog_id   
    sentence: [str]
    logic:and, or
    mode: accurate
    """
```

5. 逻辑搜索（and,or,not）  暂定，二期不一定上       #DONE
```python
    def search_dialog_by_text_5(self, sentence, mode="accurate"):
        '''
        Description:按逻辑’或‘和’与‘进行组合精确查询
        Params:sentence:{'AND':[],'OR':[],'NOT':[]}  
        Return:
        [{"dialog_id": <string>,'transcripts':<string>,'highlight':dict},{}...]
        若无符合条件的结果则返回空列表
        '''

```