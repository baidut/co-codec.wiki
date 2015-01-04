目的：移植新熵编码方式

定位熵编码相关的类
------------------

通过全工程查找entroy定位到抽象类EntropyParser，绘制UML类图如下：

<img src="images/jpeg-ls/UMLClassDiagramGraph-EntropyParser.png"/>

要扩展新的熵编码器只需要完成扩展抽象基类EntropyParser，实现接口即可。

相关的接口如下（虚线包裹）：

<img src="images/jpeg-ls/DeclarationGraph-EntropyParser.jpg"/>

分析类的外部调用关系
--------------------

那些类中有EntropyParser类的指针？全工程查找EntropyParser：

<img src="images/jpeg-ls/searchResultForEntropyParser.JPG"/>

可以看出，除了子类外只有Scan类与EntropyParser交互。

进一步搜索指针m_pParser，可以看到Scan对熵编码器方法的调用情况

<img src="images/jpeg-ls/searchResultFor'm_pParser'-1.JPG"/>

在void Scan::CreateParser(void)方法里根据不同的配置信息实例化不同的子类，构造不同的熵编码器。

<img src="images/jpeg-ls/searchResultFor'm_pParser'-2.JPG"/>

分析类的内部调用关系
--------------------

<img src="images/jpeg-ls/ClusterCallButterflyGraph-EntropyParser.jpg"/>