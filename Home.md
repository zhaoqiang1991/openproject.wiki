# 组件化框架实践指南
1.为什么要做组件化以及自己的思考

概要：最近正好有空，我想把之前写的组件化通信框架整理下，并且希望尽量详细，让看到这篇项目的读者知道，如何做组件化.

现在很多人都在谈模块化,很多谈的只是模块与模块之间的解耦，并且大部分讲的是通过阿里的开源项目Arouter路由进行解耦。但将一个app真正做到解耦，运行。需要解决的事情远远不止解耦。业务架构、进程间通信、资源等处理、解耦方式等都需要解决。正好之前在做出行相关的业务时候，整个快车，出租车等好几个端代码都高度耦合，需要解耦，自己也参与到其中，所以这个过程还是比较熟悉，我今天我就以之前做过的项目为例，自己写了一个demo版本的app进行演示（核心的部分demo里面都有）.

主要内容：serviceloader解耦，mvp变种框架，模块通信，lib独立运行，多端复用。

2.为什么做模块化？
谈到组件化不得不谈的一个话题就是模块化,那么下面要讲解下为什么要做模块化

(1)快读移植，支持更多复杂的业务
(2)解耦首页，减少冷启动时间。
(3)开发时减少build时间，代码责任制,按照项目模块划分，具体到组内的每个人，对于公司而言方便技术管理，对于员工本人而言更有利于技术提升。
(4)服务快捷替换,支持快速验证

3 解耦到什么程度？
首先说下，模块化究竟是什么呢？这个大家肯定都耳熟能详了：能够将不同的业务分离成不同的lib module，那么做完模块化，我们的某个业务lib 具有哪些
功能呢？ 
总结一句话：无沟通成本，快速，傻瓜式的在任何app上运行。具体就是：这个lib不耦合具体app的服务，不耦合具体app的activity，Fragment。只要给我
一个app（壳子），通过它的baseActivity，和他们的服务，我就可以非常快速的将这个lib在那个app上运行.

（1）可以无侵入式的配置各种服务
我们知道每个app都会提供账户信息(登录服务),设备信息，网络服务，图片加载服务，埋点统计服务，下拉刷新样式，错误状态等。每一个app的这些服务可能都不一样，
比如美团使用的网络服务是okhttp，而点评使用的是长连接。所以我们的业务逻辑lib不能耦合这些具体的服务。只能耦合服务抽象而来的接口。在具体app使用的时候，
我们再把app的服务提供给这个lib。那么这些服务怎么给呢？如果当需要服务时，我都留了一个传参的口子，这样我就需要把app的服务一个个塞到lib中需要的地方。
这样成本太大了。我不希望这么麻烦，我希望的方式是直接把服务实现作为txt文本放在app的某个文件夹，你这个lib就能给我运行。这样我几乎不用管lib里面是什么东西。
你只要给我一个业务lib，我添加一个txt文本，就能运行了

(2)lib快速便捷多端使用
说下不耦合activity，我们知道每个app有自己的baseAtivity，baseFragment，在里面做统计，处理异常、某些库的初始化等功能。除此之外，每个app的actionBar也不一样，每个页面在不用的app中manifest的schema也不一样。所以在lib中的业务，如果是一个业务，我们不能直接写成Activity，而应该是一个view/fragment，这样对于任何一个app，我们直接新建一个activty，然后把lib中的页面放到那个activity中即可。同样，考虑的是协同合作的成本问题，我不希望在放这个页面的时候，我需要处理很多其他的东西，比如数据加载。我希望你给我这个业务页面view，我放到activity onCreate（）的setContentView（）中即可，它就能运行。别让我做其他处理生命周期，数据绑定，销毁等的事，那都是你pager内部需要做的。
(3)项目具体应该是什么样子：
  在app壳子里面依赖关系:
  dependencies {
    
    //注解处理器
    annotationProcessor project(path: ':processsor')
    //组件通信核心服务
    implementation project(path: ':serviceloader')
    implementation project(path: ':sample_baseinterface')

    //业务对外通信接口
    implementation project(":login_module_api")
    //具体业务实现
    implementation project(":login_module")

    implementation project(":home_module_api")
    implementation project(":home_module")
 4.组件的设计和拆分
  （1）工作量评估
  （2）公共资源，model，utils等的拆分
  （3）组件的插拔式，组合式设计  
  （4）组件架构设计
      （一）mvp框架含义
      mvp框架总体来说适用于android的场景需求。m代表model，提供数据；v即view，提供的是供presenter调用的view相关的方法；p 即presenter，
      提供的是页面里触发动作的逻辑方法
      (二)官方mvp框架的缺点
         mvp框架网上有很多，官方也推荐了mvp框架。和一般的区别是：用contract来承载view和presenter的接口定义。用fragment来实现view接口。不过官方使用fragment来 
        实现view，也有它的无奈。为什么说它无奈呢？对于view层的接口，使用fragment来进行实现，主要是因为fragment有生命周期。但fragment太笨重了。试想一下，我有一个 
        页面，里面有四五块内容。为了以后的各块内容的移动、去除、移植更方面，我希望每一块内容都做成mvp形式，块与块之间不耦合。那么官方的这个mvp框架就不适用了。因为你不 
        可能在一个页面写5个fragment把。android的activity中不建议写那么多的fragment，fragment典型的使用场景是ViewPager.

      (三)方案1
        那么变通一下，5块内容的view层，不再用fragment实现，而只是一个个普通的view，每个view监听事件的响应还是在view中进行（调用各自的presenter方法）。而对于整个 
        页面的初始化加载或者下拉刷新加载，这5块内容共用一个fragment，在这个fragment的onStart（）和下拉刷新的监听回调中加载5块内容对应的presenter的方法。然后在 
        fragment的onCreateView（）中把5块内容的view填充进来。5块内容之间可能还需要通信，数据交流，这些借助presenter在fragment中进行。
      (四)方案二,带生命周期的mvp：lifecycle-mvp

       方案1是没有问题的，在刚开始的几个版本还是可以的，但通过几个版本的迭代，我发现了一些问题：presenter太乱，太散，太多。fragment需要持有所有的presenter，在onStart（）时load（）数据。各自的view也需要持有各自的presenter。并且view和presenter之间需要互相set（）。你还需要在activty或者fragment的onDetroy（）方法中管理presenter。总体让人觉得很乱。尤其是如果你的组件需要被别人使用，或组件用需要用到其他app时，其他人拿到你的组件，你要关心两个东西view和presenter，他得知道这两个东西里面的方法，并且他需要在activty/fragment的生命周期中关联他们并调用一些方法。嗯。这个过程肯定存在的大量沟通成本~

   5.接口抽离，模块划分
   前面已经阐述了模块化的准备工作，接下来我们需要做什么呢？根据前面介绍的原项目耦合结构，我们知道我们以前的项目直接依赖了各种service的具体实现。我们接下来要做的是把这 
   些具体service实现用接口来剥离：
  (1)采用方案,SPI,官方serviceloader
   我们的实现类都被对应的接口所代替。但就这一步本身来说，并没有太大的难度：找到以前服务调用的地方，然后换成接口调用。无非就是有些服务用的比较多，换起来繁琐一些。但我们现在需要考虑一个问题：服务的实现，我们怎么给？首先想到的是，我们留一个参数来传入。但这种方式会导致将来使用lib的时候，沟通成本太大：你需要告诉别人哪里哪里我需要传入什么类型的参数。不然你这个lib就没法运行。我不希望别人在使用你lib的时候，还需要去内部查下你的代码是什么，应该怎么传参数。我希望 别人在使用的时候，对他们来说，lib是尽量透明的。不需要知道lib内部写的是什么，只需要在外部配置一个txt的文本就可以运行lib！那应该怎么做呢？
其实java很早就提供了这种类似的功能：在资源目录META-INF/services中放置提供者配置文件，然后在app运行时，遇到Serviceloader.load(XxxInterface.class)时，会到META-INF/services的配置文件中寻找这个接口对应的实现类全路径名，然后使用反射去生成一个无参的实例

(2)对官方serviceloader改进
serviceloader没有缓存功能。因为对于服务来说，大部分我们都需要使用单例模式，而不会频繁的生成新的实例。
serviceloader使用无参的构造方法进行构建实例。这点不用多说，肯定需要改进。谁的服务构建的时候不需要传入参数呢？
serviceloader没有预检查等问题。因为在运行时，需要在配置文件中去寻找接口对应的实现类名。那么肯定会遇到接口名写错了，类名写错了，配置方式写错了，找不到接口实现类等，这些错误在编译器是发现不了的。同时，使用serviceloader是一种非显式的调用服务实现类方式，如果不在proguard中保护这些实现类，那么肯定会被shrink掉。除了proguard问题外，配置文件写在资源目录META-INF/services下对于一些手机（三星）也有兼容问题。最后，考虑servic配置文件手动注册的缺点，serviceloader需要提供自动注册功能。
对于上面三种情况的处理，第一点很容易解决。提供一个缓存就可以了，不多说
 (3) serviceloader构造实例
我们让所有使用serviceloader加载服务的接口都实现Iprovider接口。Iprovider接口提供了一个init(Context context)方法。这样所有的服务实现类都需要实现init（Context）方法，在里面做原构造方法里需要做的初始化逻辑。因此，我们在调用serviceloader加载服务的时候就类似这样

  ModuleInterface cl =  ServiceLoader.load(ModuleInterface.class,null).get(0);

  (4)serviceloader预处理---gradle插件
 第三个需要解决的问题是serviceloader的预检查等。这个解决方法就是写一个gradle插件。插件的大体流程是

我们在build的某个阶段拿到所有编译后的class文件（夹）和jar包。
使用javassit确定哪些类被@autoService修饰，配置文件中如果不存在，在其添加。
查看serviceConfig配置文件里面的格式是不是正确。
通过javassit来确定serviceConfig配置文件里面的类是不是在项目中存在，接口类是不是实现了Iprovider接口。
具体实现可以参考项目的plugin这个module
6.页面中间的跳转

页面跳转也是app中需要重视的一个事情，因为它是模块化的门户，涉及到页面与页面，其他app、i版到页面之间的通信问题。虽然看起来简单，但如果设计不合理，那么模块化入口的代码优雅度，crash数量，页面降级，运营协作等方面都会受到影响。
对于页面间的跳转，我们的一般做法：

如果这个类页面没有隐式跳转功能：

那么直接在其他页面首先
获取intent（getContext（），TargetActivity.class），然后intent添加参数。
最后starActivity（getContext（）， intent）。
在目标activty 的onCreate（）里面getIntent（）.getString(xx_key,defaultValue)等获取参数;
如果xx_key对应的value不合法或者解析错误，比如movieId=0，或者等于“”。那么应该跳转到一个其他页面或者跳转失败。
如果这个页面配置了隐式跳转功能：

那么在其他页面你首先得创建一个createXxxActivityIntent（）的utils方法，在里面传入落地页的path，参数key，参数value。
在manifest中声明。
在目标activty 的onCreate（）里面getIntent（）.getData（）.parseBoolean(xx_key,defaultValue)...等获取参数
如果xx_key对应的value不合法或者解析错误，比如movieId=0，或者等于“”。那么应该跳转到一个其他页面或者跳转失败
 

 
 

   

 

 

       
        
 
 


  
}


 

 

 






