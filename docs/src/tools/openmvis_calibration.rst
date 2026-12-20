.. _openmvis_calibration:

用 OpenMVIS 标定 CyperStereo 四目惯性模组
=========================================

CyperStereo 出厂时已经带有标定文件，可以直接运行 VINS-Mono、VINS-Fusion 和 ORB-SLAM3。使用一段时间后如果需要重新标定，可以继续按 :ref:`Kalibr 标定教程 <calibration_tool>` 操作，也可以用本文介绍的 **OpenMVIS**\ 。Kalibr 教程标定中间两个相机（cam0、cam1）和 IMU；本文用同一块标定板、同一个采集节点，把\ **四个相机**\ （包括外侧两个 200° 相机）和 IMU 一起标定。录制时加上 cam2、cam3 两个话题，这个 bag 也可以交给 Kalibr，两个工具的结果可以互相对照。

OpenMVIS 是一个开源的相机 + IMU 标定工具箱（GPL-3.0），网站 https://openmvis.com\ ，代码 https://github.com/openmvis/openmvis\ 。它的特点：

- **不需要 ROS。** 用 pip 安装，直接读取 ROS1 bag 文件。
- **四个相机和 IMU 一起标定。** 输出每个相机的内参、相机之间及相机到 IMU 的外参、每个相机的时间偏移 :math:`t_d`\ ，还有 IMU 内参（陀螺和加速度计的尺度与轴间误差）以及陀螺–加速度计之间的时间偏移 :math:`t_{ga}`\ 。
- **200° 镜头也能用。** 使用 ``kb4`` 模型（与 Kalibr 的 ``pinhole-equi`` 是同一个多项式），在离光轴 90° 以外依然有效，所以标定板可以一直移到图像边缘。
- **输出 Kalibr 格式。** 结果里有 Kalibr camchain 文件，原来读取 Kalibr 结果的 VINS / ORB-SLAM3 流程不用修改。
- **自带 HTML 报告**\ ，并给出 GREEN / YELLOW / RED 的结论。

OpenMVIS 团队已经标定过一台 CyperStereo，结果见 OpenMVIS 的设备页：\ https://openmvis.com/devices/cyperstereo/\ 。

本教程分五步：

1. 安装 OpenMVIS
2. 先用公开的 CyperStereo 数据试一遍（可选）
3. 录制自己的标定数据
4. 标定每个相机
5. 相机–IMU 联合标定，并查看结果

--------------

1. 安装 OpenMVIS
----------------

需要 Linux 或 macOS，以及 Python 3.11 或 3.12（3.13 暂不支持）。

.. code-block:: bash

   python3.12 -m venv mvis-env && source mvis-env/bin/activate   # 或 python3.11
   pip install "pymvis[apriltag,ros1]" huggingface_hub
   mvis check --env --smoke

- **包名：** 安装的包叫 ``pymvis``\ ，命令是 ``mvis``\ 。
- ``apriltag``： AprilGrid 标定板检测。\ ``ros1``： 读取 ROS1 / ROS2 bag，纯 Python 实现，不需要安装 ROS。
- **NumPy 要保持在 2 以下。** pip 版的 GTSAM 是基于 NumPy 1.x 编译的，所以 OpenMVIS 固定了 ``numpy<2``\ 。不要在同一个环境里升级 NumPy。

2. 先用公开数据试一遍（可选）
-----------------------------

OpenMVIS 在 Hugging Face 上公开了一段 CyperStereo 的标定录制，以及对应的配置文件。不需要账号：

.. code-block:: bash

   hf download calibench-vi/community --repo-type dataset \
     --include "cyperstereo/README.md" --include "cyperstereo/config/*" \
     --include "cyperstereo/data/cyperstereo_imu_calibra2_lite.bag" \
     --local-dir calibench-community
   cd calibench-community/cyperstereo
   mvis cam-imu -c config/lite/cam_imu.yaml

- **大小和耗时：** 约 0.7 GB，在台式机上大约 8 分钟。
- **结果：** 写在 ``replay/`` 文件夹里，可以和设备页上的数值对比。
- **lite 录制：** 每帧都保留（彩色 JPEG，质量 95），IMU 数据完整。设备页上的数值来自完整录制（9.3 GB）；两者的差别不超过 0.04 mm、0.004 ms 和 0.04 mrad。

这一步跑通，说明安装没有问题，也可以先熟悉一下输出的报告。

3. 录制标定数据
---------------

3.1 标定板
~~~~~~~~~~

使用 SDK 教程里同一块 AprilGrid 标定板 ``april_6x6_80x80cm``\ （6 × 6 个 tag，\ ``t36h11``\ ）。

- **量一下实际打印的 tag 边长**\ ，填到下面配置里的 ``tag_size``\ （单位：米）。所有距离的尺度都来自这个值。
- ``tag_spacing`` 是 tag 之间的间隙与 tag 边长之比，按 SDK 提供的 yaml 是 0.3。
- **标定板要平整**\ ，最好贴在硬板上。

3.2 启动采集节点并录制
~~~~~~~~~~~~~~~~~~~~~~

按照 :ref:`SDK 标定教程 <calibration_tool>` 中的步骤安装 SDK，并启动 ROS 采集节点：

.. code-block:: bash

   cd ~/CyperstereoSDK/ros
   source ./devel/setup.bash
   rosrun CyperstereoRos capture_image_imu

然后录制\ **四个相机**\ 和 IMU。注意：Kalibr 教程只录 ``/cam0/image_raw /cam1/image_raw /imu0``\ ，那样的 bag 里没有外侧两个相机，需要按下面的命令重新录制：

.. code-block:: bash

   rosbag record -O cyperstereo_calib.bag \
     /cam0/image_raw /cam1/image_raw /cam2/image_raw /cam3/image_raw /imu0

3.3 怎么动
~~~~~~~~~~

- **时长：** 40–90 秒就够。公开的那段录制只有 39.5 秒，标定结果也是 GREEN。
- **转动：** 绕三个轴都要充分转动，平移也要有。保持动作平稳，避免运动模糊。
- **视野：** 让标定板依次出现在\ **每个相机**\ 的视野里，并且\ **移到图像边缘**\ ，200° 的镜头尤其要这样。如果标定板只在图像中心附近出现，焦距和外参在光轴方向上会互相耦合，杠杆臂可能偏差几毫米。
- **曝光：** 尽量用固定的短曝光。
- **更多说明：** https://openmvis.com/guides/calibration-motion/

3.4 检查录制
~~~~~~~~~~~~

.. code-block:: bash

   mvis inspect cyperstereo_calib.bag

这个命令会列出每个话题的消息数、频率和时长。确认四个相机的帧数基本一致（相差不超过 1 帧），\ ``/imu0`` 约 200 Hz。相机的频率一栏可能低于实际帧率，以帧数为准。

最后的 ``status`` 为 WARN 时，命令会以非零状态退出；看 ``findings`` 里的说明即可。例如录制的图像是 JPEG 压缩格式时，会提示有损压缩可能影响角点精度。SDK 录制的原始图像不会出现这个提示。

4. 标定每个相机
---------------

先单独标定每个相机的内参，作为联合标定的初值。在 bag 所在的文件夹里，把下面的内容保存为 ``cam_only_cam0.yaml``\ ：

.. code-block:: yaml

   mode: cam
   input:
     cameras:
     - camera_id: 0
       name: cam0
       source_type: rosbag_topic
       source_path: cyperstereo_calib.bag
       topic: /cam0/image_raw
       distortion_model: kb4        # 鱼眼模型，160° 和 200° 镜头都用它
       shutter_type: global         # 全局快门，不需要估计行读出时间
       factor_hz: 15.0
   board:
     board_type: apriltag
     rows: 6
     cols: 6
     tag_size: 0.055                # 改成你实际量到的 tag 边长（米）
     tag_spacing: 0.3
     tag_family: t36h11
   solve:
     max_iterations: 15
     max_init_frames: 100
     pixel_sigma: 1.0
     huber_threshold: 1.345
   output:
     path: results/cam0_calib.yaml
     format: yaml
   reference_camera: 0
   optimize_time_offset: false

用它生成另外三个相机的配置，然后依次标定：

.. code-block:: bash

   for i in 1 2 3; do sed "s/cam0/cam$i/g" cam_only_cam0.yaml > cam_only_cam$i.yaml; done
   for i in 0 1 2 3; do mvis cam -c cam_only_cam$i.yaml -o results/cam$i; done

- **耗时：** 每个相机大约 1–5 分钟，主要花在标定板检测上。
- **报告：** 每个 ``results/cam<i>/`` 里都有一份 HTML 报告。
- ``camera_id``： 四个配置里都保持 ``camera_id: 0`` 不变，下一步合并时再重新编号。

把四个结果合并成一个文件，按 ``id`` 0–3 编号，与 ``cam0``–``cam3`` 的话题顺序对应：

.. code-block:: bash

   python3 - <<'EOF'
   import yaml
   cams = []
   for i in range(4):
       c = yaml.safe_load(open(f"results/cam{i}_calib.yaml"))["cameras"][0]
       c["id"], c["name"] = i, f"cam{i}"
       cams.append(c)
   yaml.safe_dump({"cameras": cams}, open("camera_input.yaml", "w"), sort_keys=False)
   EOF

.. note::

   **已有 Kalibr 结果？** ``camera_input.path`` 也可以直接指向 Kalibr 的 camchain 文件（例如 ``cyperstereo_imu_calibra-camchain.yaml``\ ）。这样可以跳过这一步，直接做联合标定。

5. 相机–IMU 联合标定
--------------------

把下面的内容保存为 ``cam_imu.yaml``\ ：

.. code-block:: yaml

   site:                            # 录制地点，用来计算当地重力；改成你所在的城市
     latitude_deg: 22.54
     longitude_deg: 114.06
     altitude_m: 20
     name: Shenzhen, China
   mode: cam-imu
   input:
     format: ros1
     path: cyperstereo_calib.bag
     cam_topics:
     - /cam0/image_raw
     - /cam1/image_raw
     - /cam2/image_raw
     - /cam3/image_raw
     imu_topics:
     - /imu0
     window_mode: motion            # 自动选取运动最充分的一段
     segment_length: 80.0           # 秒
   board:
     board_type: apriltag
     rows: 6
     cols: 6
     tag_size: 0.055                # 与第 4 步相同
     tag_spacing: 0.3
     tag_family: t36h11
   camera_input:
     path: camera_input.yaml        # 第 4 步的结果，或 Kalibr camchain
   solve:
     max_iterations: 40
     rms_gate_px: 3.0
     estimate_t_ga: true            # 估计 IMU 的陀螺–加速度计时间偏移
     sigma_g: 0.0006                # BMI088 噪声参数，与 OpenMVIS 设备页所用的相同
     sigma_bg: 1.42e-05
     sigma_a: 0.005
     sigma_ba: 0.000382
   estimate:
     camera:
       intrinsics: true             # 联合标定时继续优化相机内参
       tr: false
       td: true                     # 每个相机相对 IMU 的时间偏移
       extrinsics: true
     imu:
       intrinsics: dw_da            # IMU 内参：陀螺和加速度计的尺度与轴间误差
       model: calyx
       extrinsics: true
       td: true
   output:
     path: results/cam_imu/cam_imu.json

运行：

.. code-block:: bash

   mvis check -c cam_imu.yaml
   mvis cam-imu -c cam_imu.yaml

40 秒左右的录制，在台式机上大约 7–10 分钟。

5.1 输出文件
~~~~~~~~~~~~

结果在 ``results/cam_imu/`` 里：

================================ =========================================================================
文件                             用途
================================ =========================================================================
``cam_imu.json``                 完整结果
``cam_imu_calib.yaml``           要部署的标定结果
``cam_imu_camchain-imucam.yaml`` 同一个结果的 Kalibr camchain 格式，下游读取 Kalibr 结果的流程可以直接使用
``cam_imu_report.html``          报告，单个文件，用浏览器打开
================================ =========================================================================

5.2 检查结果
~~~~~~~~~~~~

.. code-block:: bash

   mvis verdict results/cam_imu/cam_imu.json

- **结论：** 打印 GREEN / YELLOW / RED，以及原因。
- **读报告的顺序：** 先看总结的评级，再看 3D 设备视图，确认每个相机和 IMU 的位置与实物一致。然后看每个相机的杠杆臂和 :math:`t_d`\ ，以及 IMU 内参。
- **参考数值：** 用本教程的命令和配置，跑公开的那段 lite 录制（第 2 步），结果为 GREEN：每个相机的重投影误差中位数 0.10–0.12 px，四个相机的 :math:`t_d` 都在 0.05 ms 以内，\ :math:`t_{ga}` 为 −0.11 ms。如果你的 :math:`t_d` 明显不为零，说明时间同步可能有问题。
- **更强的检验：** 往返验证（round trip）比单看 GREEN 更有说服力，见 https://openmvis.com/guides/roundtrip/\ 。

更多资料
--------

- **安装与快速上手：** https://openmvis.com/getting-started/quickstart/
- **相机标定指南：** https://openmvis.com/guides/camera-calibration/
- **相机–IMU 标定指南：** https://openmvis.com/guides/camera-imu-calibration/
- **所有配置项：** https://openmvis.com/reference/configuration/
- **Kalibr 标定（SDK 原有教程）：** :ref:`calibration_tool`
- **问题反馈：** https://github.com/openmvis/openmvis/issues

--------------

本教程由 OpenMVIS 团队编写，并用 pymvis 0.4.4 实测。
