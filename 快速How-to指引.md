## 如何设置在看题时允许下载的文件（如大样例）
若要添加的文件为foo.bar  
在init部分添加  

    filemode[3]["foo.bar"]["download"] = true;

## 如何不用spj设置误差判断
更改run部分原有的  

    if (diff_ret["verdict"])

_例如：_  
绝对误差改为

    if (diff_ret["max_abs_diff"]>0.01)

相对误差改为

    if (diff_ret["max_rel_diff"]>0.0001)

## 如何在编译时开启O2开关
将compile函数的第五个参数赋为true（默认为false），例如

    compile(range(0,3),submission["SRC"],"SRC","EXE",true);

## 如何使用vjudge_hack功能
使用vjudge_hack可以将提交转交至[vjudge](http://acm.hust.edu.cn/vjudge/toIndex.action)，但要求评测机有Internet访问，而且评测时间会稍长。如果在评测机无法访问到vjudge的情况下评测，评测会在连接超时后结束。

脚本很简单，以pid=4119为例：

init part:

``` c
// filemode, submission and result are global array used by the judge.
filemode[2]["SRC"]={"language":{"c","c++","c++11","pascal"}};
```

run part:

``` c
result[0] = vjudge_hack(submission["SRC"], read("SRC"), "SRC", "POJ", 10763);
if (result[0]["status"] == "accepted")  // lowercased. other oj may differ
  result[0]["score"] = 100;
else
  result[0]["score"] = 0;
```

init部分对选手提交的"SRC"文件进行了注册。run部分直接调用vjudge_hack函数，其中参数依次为语言、代码、文件名、事实上要提交到的OJ名（与vjudge格式一致）、vjudge上的题号（不是原OJ题号），目前支持其中的ACdream、CSU、CodeChef、CodeForces、FZU、Gym、HDU、HUST、NBUT、POJ、SPOJ、UESTC、URAL、UVA、UVALive、ZOJ OJ。函数返回评测结果，将此结果作为测试点0的结果，接着还要手动指定分数。

**注意**：由于在Fortuna OJ上使用此功能时是自行编写整个脚本，所以OJ并不能自动生成测试点信息，你需要打开Data Grouping选项卡,手动添加测试点0。