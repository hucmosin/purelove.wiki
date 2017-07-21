<strong><h1>PureLove框架介绍</h1></strong>

<p><strong></h3>PureLove的目录结构为</h3></strong></p>

<div id= "ml">
  <p>api        #框架支撑函数</p>
  <p>custom     #自定义函数库，可以添加生成shellcode的库等等其他</p>
  <p>example    #模块示列</p>
  <p>logs       #模块加载文件，后续将加入数据库</p>
  <p>modules    #模块利用支持函数</p>
  <p>payloads   #模块存放函数</p>
  <p>thirdparty #第三方库</p>
</div>

<strong><h3>使用说明</h3></strong>
<p>启动purelove.py主程序,因为该项目处于前期，所以界面先凑合吧！</p>

<pre>
--------------------------------------------------------------------------------


              _____  _    _ _____  ______ _      ______      ________
             |  __ \| |  | |  __ \|  ____| |    / __ \ \    / /  ____|
             | |__) | |  | | |__) | |__  | |   | |  | \ \  / /| |__
             |  ___/| |  | |  _  /|  __| | |   | |  | |\ \/ / |  __|
             | |    | |__| | | \ \| |____| |___| |__| | \  /  | |____
             |_|     \____/|_|  \_\______|______\____/   \/   |______|



--------------------------------------------------------------------------------


       =[               purelove v1.0.0                      ]
+ -- --=[                                                    ]
+ -- --=[                  by mosin                          ]
+ -- --=[ Guthub Url: http://www.github.com/hucmosin/purelove]

ple >

</pre>
<p>打开帮助,功能很简单，后续将会逐渐添加更好的功能<p>
<pre>
ple > help


Purelove Main Console Help
--------------------------

    ?           Show the main console help
    help        Show the main console help
    use         Select an module by name
    exit        Exit the console
    show        Display module by name and path
    version     Show console version
    search      Find modules from directories
    shell       Windows cmd and Linux shell
    cls/clear   Clean screan


ple >
</pre>
<p>查看当前模块，利用show命令</p>
<pre>
ple > show

PureLove Modules
----------------

   Name                                                   Disclosure Date     Rank                Descriptions                            
   ----                                                   ---------------     ----                ------------                            
   payloads\java-rmi                                      2017-06-15          高                 java RMI反序列化漏洞              

   payloads\mulit\hander\hander                           2017-07-13          高                 监听                                  

   payloads\mulit\shellcode\shellcode_hex                 2017-07-14          高                 HEX                                     

   payloads\web\s2-045                                    2017-07-17          高                 st2-045漏洞利用  
</pre>

<p><h2>利用模块，use命令</h2></p>
<pre>
ple > use payloads\java-rmi
ple payloads(java-rmi) > show options

Module options (payloads\java-rmi) :


	Name                               Current Setting                    Required                           Description                        
	----                               ---------------                    --------                           -----------                        
	debug                                                                                                    用于调试，排查poc中的问题
	port                               18889                              no                                 端口                             
	mode                               payload                                                               执行exploit,或者执行payload  
	target                             122.189.200.50                     no                                 目标                             

</pre>

<p><h2>一样查看帮助命令</h2></p>
<pre>
ple payloads(java-rmi) > help


Module Main Console Help
-------------------------

    info        Display module information
    set         Set module parameters
    show        show options settings information
    run         Run Module
    exploit     Run Module
    unset       Unset options

</pre>
<p><h2>set给参数</h2></p>
<pre>
ple payloads(java-rmi) > set target 59.44.149.46
target => 59.44.149.46
ple payloads(java-rmi) > show options

Module options (payloads\java-rmi) :


	Name                               Current Setting                    Required                           Description                        
	----                               ---------------                    --------                           -----------                        
	debug                                                                                                    用于调试，排查poc中的问题
	port                               18889                              no                                 端口                             
	mode                               payload                                                               执行exploit,或者执行payload  
	target                             59.44.149.46                       yes                                目标                             


</pre>