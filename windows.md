一、woindow下载dos下关机
   1、进入cmd输入关机命令
    shoudown -s -t xx //xx代表关机延时时间(秒)，00表示即时关机，有时候windows提示n分钟后关机，但实际是你设定的时间
   2、在几点关机
    at 22:00 shutdown -s //22:00关机，
   3、取消关机
    shutdown -a    (取消关机，重启，注销等指令)
   说明：s关机，r重启，l注销

   4、直接在“运行”输入指令使电脑关机
     Shutdown.exe -s -t 30 //30秒后关机
     Shutdown.exe -r -t 30 //30后重启电脑
     Shutdown.exe -l -t 30 //30后注销
     
      