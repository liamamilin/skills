# 示例：SQLite 读写并发

意图：单机应用需要读者保持快照、写者能够提交。槽位 D3：在独立连接、读事务未结束时，写者提交成功，读者仍看到旧快照。

候选 WAL：官方 [WAL 文档](https://www.sqlite.org/wal.html) 描述读写并行及单写入者约束。候选 DELETE：可能因读锁阻止提交。实际验收使用两个连接、固定初始数据、比较提交状态及读者可见性。若要求多个并行写者或网络文件系统，重新检查适用条件。

不要把 WAL 的并发能力当成断电持久性的证明。同步配置、错误处理、备份和实际工作负载需独立验收。此示例的研究记录见 [SDCE 试点](https://github.com/liamamilin/coordinate/blob/main/research/domain-cognitive-engineering/studies/resource-mapping-pilot.md)。
