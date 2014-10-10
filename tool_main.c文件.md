tool_main.c文件在/src目录下<br/>
其中包含`main()`函数，是程序的入口点，我们首先从这里开始<br/>
- - -
tool_main.c文件中主要的函数：
* `main_checkfds()`
* `memory_tracking_init()`
* `main_init()`
* `free_config_fields()`
* `main_free()`
* `main()`
- - -
看源码的时候，将每个文件中的每个函数都好好看一遍可能会丧失主线，所以我们先不管其他函数，直接看`main()`函数（另外先忽略函数中的宏条件判断）
```c
int main(int argc, char *argv[])
{
    CURLcode result = CURLE_OK;
    struct GlobalConfig global;
    memset(&global, 0, sizeof(global));
    main_checkfds();
    memory_tracking_init();
    result = main_init(&global);
    if(!result) {
        result = operate(&global, argc, argv);
        main_free(&global);
}
```  

- - -  
此时会发现main函数非常之简单  
我们逐句进行分析  
`CURLcode result = CURLE_OK;`

> 这句话定义一个CURLcode类型的result，初始化值为CURLE_OK 
