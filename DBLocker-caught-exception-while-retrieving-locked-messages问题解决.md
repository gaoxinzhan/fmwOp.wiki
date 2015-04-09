SOA运行一段时间后，发现业务事件接口批量报错，检查系统日志，在日志中发现频繁报错:

> DBLocker caught exception while retrieving locked messages
> java.lang.NullPointerException
> at java.io.ByteArrayInputStream.(ByteArrayInputStream.java:89)
> at oracle.tip.mediator.common.error.ErrorDBLocker.getMediatorMessage(ErrorDBLocker.java:171)

根据问题，在SOA表中查询：

`SELECT * `
`FROM   mediator_case_instance `
`WHERE  recoverable = 1 `
`AND    (STATUS = 'ready' OR STATUS = 'locked') `
`AND    fault_obj IS NULL;`

发现有若干条被“locked”，但是EM中显示为“Fault”。

##解决方案:

执行以下的更新语句(OFMP_SOAINFRA用户)来移除这些被锁定的实例。

`UPDATE mediator_case_instance `
`SET    STATUS = 'completed'`
`WHERE  recoverable = 1`
`AND    STATUS = 'locked'`
`AND    fault_obj IS NULL;`

不需要重启，DBLocker错误应该不会再出现了。