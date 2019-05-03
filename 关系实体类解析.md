### 关系实体类解析

***

<br/>  

* #### 流程：  

1. 关系操作采用静态泛型调用，例如`SqlRelation<T,R,C1,C2...>` 第一次静态调用将触发构造函数。

1. 构造函数中把指定的泛型类型送入`SqlRelationMaker`解析。

1. `SqlRelationMaker`把关系类解析成`SqlRelationModel`。

1. `SqlRelationModel`被`RelationTemplate`组装成SQL字符串，涉及的模板包括：
>`RelationSelectTemplate,RelationUpdateTemplate,RelationInsertTemplate`。
<br/>  

* #### 一个结果的倒序如下图： 

 ![VasilyRelation](https://github.com/NMSAzulX/Vasily/blob/master/Image/Relation.png)  

<br/>  

 * #### 流程与产出表:

|    序号    |          流程          |   可用产出物   | 
| :----: | :----------------------------------------: | :----------------------: |
| 0 |	VasilyRunner + IVasilyNorml	| TEntityType |
| 1 |	REntityType + SqlRelationMaker	| SqlRelationModel &lt;REntityType &gt; |
| 2 |	SqlRelationModel &lt;REntityType &gt; + Template	| SqlRelation&lt;REntityType &gt; |  

<br/>  


***
