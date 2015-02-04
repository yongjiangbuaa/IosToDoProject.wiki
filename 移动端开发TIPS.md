#安卓入门书
#####Activity生命周期





#IOS 入门书



####OC概念复习
#####1. 对象是构造App的砖块
Objects Are Building Blocks for Apps

#####2. 类是对象的蓝图，模板
Classes Are Blueprints for Objects


#####3. 对象间通过消息通讯
 Objects Communicate Through Messages

		
		[somePerson sayHello];
		
![image](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/Art/programflow1_2x.png)
#####4. 协议，接口。其他任何类都可以实现
这样，两个继承关系很远的毫不相干的对象能够通信，共同完成一件事。
Protocols Define Messaging Contracts
![image](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/Art/protocol_2x.png)



  
####概念定义
![image](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/Art/setup_2x.png)

####UI设计

![image](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/Art/ModelViewController_v_2x.png)


####视图层级 

	场景1			
	window(UIWindow)
	|
	|————view1(UIView)
	|		|
	|		|——view12
	|		|——...
	|		|——view1n
	|		|——view13
	|		
	|————view2
	|		|——view22
	|		|——view23
	|...

####使用Storyboard工具布局视图

####交互定义
视图控制器
![image](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/Art/view_layer_objects_2x.png)

####Actions

	UI对象方法	
	IBAction关键字指明该方法是连接UI对象（InterfaceBuilder创建的视图对象）的动作
	- (IBAction)restoreDefaults:(id)sender;
	
####Outlets
UI对象引用
	
	@property (weak, nonatomic) IBOutlet UITextField *textField;
	
####Controls
控制器，UI对象如按钮，侧边栏，输入框，导航。你的代码通过控制器接收UI交互消息

#####三类UI事件
触控Touch and drag events 
编辑Editing events 
取值变化Value-changed events

####导航控制器
Navigation Controllers
在多个视图层级间转换。多个场景


###示例Demo 制作	

####用storyboard画UI
1. 从对象库拖拽单视图控制器到storyboard创建AddToDoItem场景

![image](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/Art/segue_2x.png)
2. 把场景内嵌放入导航控制器场景，场景上方得到导航条。

	Editor->Embeded->Navi. 它自带回退按钮
3. 在ToDoListTableViewController.m的@implementation创建回退时动作方法unwindToDoList。回退时调用

		- (IBAction)unwindToList:(UIStoryboardSegue *)segue {
		}
4. 链接导航回退到unwindToDoList
![image](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/Art/action_segue_menu_exit_2x.png)
3. 拖拽导航按钮到导航条。制式导航按钮Cancel，Save，+.也可自定义
4. 拖拽tableViewControler新建场景 ToDoList

5. 入口拖拽到ToDoList，打开应用，闪屏后的第一个画面是他

![image](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/Art/storyboard_entry_point_drag_2x.png)
6. 拖拽导航按钮+指向AddToDoItem。

![image](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/Art/drag_from_add_button_2x.png)

![image](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/RoadMapiOS/Art/cancel_to_exit_drag_2x.png)
7. 增加数据存储见代码


