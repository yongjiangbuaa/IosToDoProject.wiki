# 制作ios静态库


####如何制作静态链接库（以下简称lib）。我使用的第一种

1. 新工程。创建工程的时候选Framework&Library -> cocoa touch static library，就直接创建了一个静态链接库工程，默认会有两个跟工程名相同的.h和.m，继续添加文件，m都会自动加入到Build Phases->Compile Source中，表示这些代码会被编译进lib中，你可以删掉你不希望被编译的。
创建工程名SuspensionButton

2. 项目工程，想抽取一个lib出来，就add target，也是选Framework&Library -> cocoa touch static library。在xcode navigator里会多一个文件夹，和你新创建的target同名。同样，你可以在Build Phases->Compile Source里，添加你希望加入到lib中的文件。


####示例
* 以创建新工程为例。创建后自动生成了target用于编lib。生成的.h和.m文件都自动加入此target。
![image](/Users/gengyj/Documents/创建ios静态库工程.png)

* 选择sheme为真机和模拟器分别创建不同的lib，如果要一个lib既能用于真机，又能用于模拟器。使用命令
	
		lipo -create sim.a dev.a -ouput libXX.a 

* 创建target生成产品
现在构建并运行你的库。你会注意到Xcode的”Run”按钮只是执行了一次构建，而并不能真正的运行库去查看效果，因为并没有真正的app。
 
静态库的后缀名是.a而并不是一个.app或者.ipa文件。可以在工程导航栏中的Products文件夹下找到生成的静态库。右键点击.a文件并在弹出菜单中选择Show in Finder。

![image](http://www.cocoachina.com/cms/uploads/allimg/131204/4196_131204095622_1.png)

Xcode会在Finder中打开文件夹，你可以看到以下类似的结构:
![image](http://www.cocoachina.com/cms/uploads/allimg/131204/4196_131204095632_1.png)

####创建通用库
你可以让Xcode执行一段创建通用库的命令行脚本来为你做这件事。
Xcode中一个集合目标可以一次构建多个目标，包括命令行脚本。在Xcode菜单中选择File/New/Target，选择iOS/Other并点击Aggregate，如图:
![image](http://www.cocoachina.com/cms/uploads/allimg/131204/4196_131204095838_1.png)

将目标命名为UniversalLib，确保选中自己的库工程，如图:
![image](http://www.cocoachina.com/cms/uploads/allimg/131204/4196_131204095847_1.png)
在工程导航视图中选中ImageFilters，然后选择UniversalLib目标。切换到Build Phases标签；在这里设置构建目标时将要执行的动作。
![image](http://www.cocoachina.com/cms/uploads/allimg/131204/4196_131204095915_1.png)

现在你需要设置脚本项。在通用库target的BuildPhrases展开Run Script模块，在Shell行下粘贴如下代码:

	# Sets the target folders and the final framework product.
	FMK_NAME=${PROJECT_NAME}

	# Install dir will be the final output to the framework.
	# The following line create it in the root folder of the current project.
	INSTALL_DIR=${SRCROOT}/Products/

	# Working dir will be deleted after the framework creation.
	WRK_DIR=build
	DEVICE_DIR=${WRK_DIR}/Release-iphoneos/
	SIMULATOR_DIR=${WRK_DIR}/Release-iphonesimulator/

	# -configuration ${CONFIGURATION}
	# Clean and Building both architectures.
	xcodebuild -configuration "Release" -target "${FMK_NAME}" -sdk iphoneos clean build
	xcodebuild -configuration "Release" -target "${FMK_NAME}" -sdk iphonesimulator clean build

	# Cleaning the oldest.
	if [ -d "${INSTALL_DIR}" ]
	then
	rm -rf "${INSTALL_DIR}"
	fi

	mkdir -p "${INSTALL_DIR}"

	# merge binary files (i386 + armv6/armv7) into one Universal final product.
	lipo  "${DEVICE_DIR}/lib${FMK_NAME}.a" "${SIMULATOR_DIR}/lib${FMK_NAME}.a" -create -output "${INSTALL_DIR}/lib$	{FMK_NAME}.a"

	rm -r "${WRK_DIR}"

	cp -R "${SRCROOT}/SuspensionButton/SuspensionButton.h" "${INSTALL_DIR}/""
	cp -R "${SRCROOT}/SuspensionButton/SuspensionButton.bundle" "${INSTALL_DIR}/"
	
现在你已经准备好构建一个静态库的通用版本。在方案下啦菜单中选择集合目标UniversalLib，如下(不像截图上的”iOS Device”，你看到的可能是自己的设备名字):
![image](http://www.cocoachina.com/cms/uploads/allimg/131204/4196_131204100106_1.png)


在libImageFilters.a上再次选择Show in Finder查看结果。将Finder切换到列视图查看文件夹层次，可以看到一个包含库的通用版本的叫做Debug-Universal的新文件夹(或Release-Universal如果你构建了发布版本)，如下图:
![image](http://www.cocoachina.com/cms/uploads/allimg/131204/4196_131204100117_1.png)



###调试静态库
创建一个单视图工程Demo
在demo右键加入文件 lib.xcodeproj。让静态库工程成为Demo的子工程
![image](http://www.blog.montgomerie.net/user/files/easy-xcode-static-library-subprojects-and-submodules/SubprojectInTreeSmall.png)

在demo，target的build phases里选择目标依赖，加入lib的target。这样demo编译依赖于lib。如图
![image](http://www.blog.montgomerie.net/user/files/easy-xcode-static-library-subprojects-and-submodules/AddTargetDependencySmall.png)

在target denpendences下边两行，点击Link Binary With Library。链接依赖库的二进制文件。在其中选择lib.a确定。
![image](http://www.blog.montgomerie.net/user/files/easy-xcode-static-library-subprojects-and-submodules/AddLibraryToLinkSmall.png)


在链接选项中Other link flags添加-ObjC and -all_load
![image](http://www.blog.montgomerie.net/user/files/easy-xcode-static-library-subprojects-and-submodules/LinkerFlagsSmall.png)


在头文件查找路径中添加库工程的头文件路径
![image](http://www.blog.montgomerie.net/user/files/easy-xcode-static-library-subprojects-and-submodules/HeaderSearchPathsSmall.png)


接下来可能找不到图片。加入lib.bundle.记住不要copy。保持引用。

 
