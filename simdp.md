任务调度
use simdp;

` CREATE TABLE `simdp_job` (`
  ``id` int(10) unsigned NOT NULL AUTO_INCREMENT,`
  ``freq` int(10) unsigned NOT NULL DEFAULT '0',`

  `crontab // 运行周期`
  `start_datetime`
  `end_datetme`
  `delay_time // 延迟启动时间（分钟）`
`deadline // 最后完成时间`


  `title` varchar(45) COLLATE utf8_unicode_ci NOT NULL DEFAULT '',
  `priority` tinyint(1) unsigned NOT NULL DEFAULT '3' COMMENT '1-9',

pid // 注册产品id
  `callback` varchar(250) COLLATE utf8_unicode_ci NOT NULL DEFAULT '',
//plugin_report_item
//plugin_report_subscribe

  `userid` int(10) unsigned NOT NULL DEFAULT '0',
  `addtime` int(10) unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`)
) ENGINE=innodb DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

CREATE TABLE `simdp_rely` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `job_id` int(10) unsigned NOT NULL DEFAULT '0',
  `rely_job_id` int(10) unsigned NOT NULL DEFAULT '0',
rely_job_freq
  `start` smallint(5) NOT NULL DEFAULT '0',
  `long` smallint(5) unsigned NOT NULL DEFAULT '1',
  `userid` int(10) unsigned NOT NULL DEFAULT '0',
  `addtime` int(10) unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uniq_job_rely` (`job_id`,`rely_job_id`)
) ENGINE=innodb DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

CREATE TABLE `simdp_task` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `job_id` int(10) unsigned NOT NULL DEFAULT '0',
  `time` bigint(14) unsigned zerofill NOT NULL DEFAULT '00000000000000',
  `name` varchar(45) COLLATE utf8_unicode_ci NOT NULL DEFAULT '',
  `priority` tinyint(1) unsigned NOT NULL DEFAULT '3' COMMENT '1-9',
  `freq` int(10) unsigned NOT NULL DEFAULT '0',
  `status` tinyint(1) unsigned NOT NULL DEFAULT '1',
  `addtime` int(10) unsigned NOT NULL DEFAULT '0',
  `start_time` int(10) unsigned NOT NULL DEFAULT '0',
  `end_time` int(10) unsigned NOT NULL DEFAULT '0',
  `userid` int(10) unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uq_job_time` (`job_id`,`time`)
) ENGINE=innodb DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;