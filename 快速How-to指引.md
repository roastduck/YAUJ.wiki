##如何设置在看题时允许下载的文件（如大样例）
若要添加的文件为foo.bar  
在init部分添加  

    filemode[3]["foo.bar"]["download"] = true;

##如何不用spj设置误差判断
更改run部分原有的  

    if (diff_ret["verdict"])

_例如：_  
绝对误差改为

    if (diff_ret["max_abs_diff"]>0.01)

相对误差改为

    if (diff_ret["max_rel_diff"]>0.0001)

##如何在编译时开启O2开关
将compile函数的第五个参数赋为true（默认为false），例如

    compile(range(0,3),submission["SRC"],"SRC","EXE",true);
