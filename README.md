# 这是我的第一个独立项目，基于yolopose和transform，其中也设计了消融实验，希望可以对新手有所启发

# 摔倒检测系统（Fall Detection）

基于 OpenCV + [MediaPipe/YOLO] 的人体摔倒检测，PyQt5 图形界面，
支持本地摄像头实时检测和本地视频文件检测。

## 功能
- 摄像头实时检测
- 本地视频文件检测
- 检测到摔倒时 [弹窗/声音/标红框] 提示
- 界面显示 [关键点/检测框/状态]

## 技术栈
Python 3.7、OpenCV、PyQt5、YOLOv8

## 运行方式
pip install -r requirements.txt
python main.py

## 演示
![demo](sample_videos/demo.gif)   # 建议录个 GIF 放这

## 检测原理
简要说明：姿态关键点 → 判断躯干角度/高度变化 → 持续 N 帧确认摔倒
