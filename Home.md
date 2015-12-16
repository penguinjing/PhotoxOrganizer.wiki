#开发路线图

#### version 0.0 
- [x] 建立Python程序通用空框架

#### version 0.1~0.3 by penguin
- [x] 实现exif中拍摄日期字符串读取功能并将日期字符串切片成'年''月''日'三段。
    - [x] 采用Pillow 读取exif中拍摄日期字段 => 发现太复杂，转去参考exif.py 项目
    - [x] 采用exif.py 中的exifread模块，读取exif中拍摄日期字段EXIF DateTimeOriginal
- [ ] 实现按3个字符串'年''月''日'来建立目录
- [ ] 拷贝文件至指定字符串'年''月''日'组合成的字符串路径中