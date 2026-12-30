# data_catalog 说明

本目录只存放数据文件的**元数据目录**（路径、大小、列名预览），不含数据本体，不替代 `papers/`。为兼容插件单次推送体积限制，目录按约 1.25MB 分片存放。

- `local_tables_part1.csv` 至 `local_tables_part4.csv`：维护者已解压到本地 `papers/` 的 CSV/XLSX 数据表目录（共 7872 行），含 `rel_path`、`source_archive`、`inner_path`、`columns_preview`。
- `archive_tables_part1.csv` 至 `archive_tables_part11.csv`：原始资料压缩包内未落地的 `.xls` / `.dta` / `.sav` 数据文件位置目录（共 43975 行；`source_archive` 为 `（散装文件）` 时按网盘目录路径查找 `inner_path`）。
- 获取方式：在网盘分享（根目录 README 第 1 节链接与提取码 `2027`）中按 `source_archive` 找到压缩包或散装目录，再按 `inner_path` 定点下载单个文件；维护者本机若配置了本地原始资料根目录，也可在确认后按需单文件抽取。
