1. 进入维护模式  
> gpstart -m
2. 连接到master，做catalog维护，例如
> PGOPTIONS='-c gp_session_role=utility' psql postgres
3. 完成管理任务后，在进入生产模式production mode前，必须停止工具模式utility mode
> set allow_system_table_mods='dml';

> gp_segment_configuration可以维护segment的状态，修改主机名等。
4. 退出维护模式
> gpstop -m
