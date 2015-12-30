Welcome to the simrp wiki!

[报表结构定义](报表结构定义)

报表sql
报表 report
id
freq
title
data
priority

view_user
view_group
subscribe_user

whocanmodify
modify_user
modify_time
create_user
create_time
deadline // 最后完成时间

warning_mail 
warning_sms // 报警短信

pid //产品线id
tid //分类
extra


数据项 item sql :
id
freq // * 数据周期
name // * 数据标识
data_type // * single-in single-str multiple-int multiple-str
source // http or ftp
parser

crontab // 运行周期
  start_datetime
  end_datetme
delay_time // 延迟启动时间（分钟）
deadline // 最后完成时间

title
priority

whocanmodify
modify_user
modify_time
create_user
create_time

warning_mail 
warning_sms

pid //产品线id

retry // 是否重试
secret  //是否机密

extra


数据类型：
多值型（文本） multiple
id itemid  time  subkey value(varchar)

多值型（数字） multiple
id itemid  time  subkey value(bigint)

单值型（文本）single
id itemid time value(varchar)
单值型（数字）single
id itemid time value(bigint)