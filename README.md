# Triple-Task Virtual Sensing for Simultaneous PM1.0, PM2.5, and PM10 Forecasting Using a Single PM2.5 Input

This repository provides the triple-task virtual sensor model definitions, pre-trained models (`1D-CNN` and `LSTM` in `.h5`, `RF-10` and `RF-100` in `.pkl`), and an interactive evaluation notebook on an illustrative 96-hour contiguous test segment (**24-hour `PM2.5` lookback input + 72 consecutive hourly forecast targets**) from two monitoring stations (`NVC` and `CG`). The pre-trained models are the seed-42 models of the five-seed evaluation in Table 2 of the paper.

## Paper

**Title:** Triple-Task Virtual Sensing for Simultaneous PM1.0, PM2.5, and PM10 Forecasting Using a Single PM2.5 Input With Edge Profiling

**Authors:** Trong Huan Nguyen, Kien Trong Nguyen, Ly Sy Phu Nguyen, Thi Thuy Linh Do, Sheng-Hsiang Wang, Duc-Tan Tran, Dang Khoa Nguyen, and Thach Phuc Vy Le

## Structure

```text
.
├── README.md
├── LICENSE
├── requirements.txt
├── Triple-Task-PM-Virtual-Sensor.ipynb        # Model architectures, pretrained inference, and trace plots
├── pretrained_models/
│   ├── CNN_triple_{NVC,CG}.h5                 # Pre-trained Triple-Task 1D-CNN (25,443 parameters)
│   ├── LSTM_triple_{NVC,CG}.h5                # Pre-trained Triple-Task LSTM (32,963 parameters)
│   ├── RF10_triple_{NVC,CG}.pkl               # Pre-trained Triple-Task RF-10 (max_depth = 8)
│   ├── RF100_triple_{NVC,CG}.pkl              # Pre-trained Triple-Task RF-100 (max_depth = 8)
│   └── scalers_{NVC,CG}.pkl                   # Training-fitted MinMaxScalers
├── data/
│   ├── test_segment_NVC_96h.csv               # 24-h lookback + 72-h consecutive test targets at NVC
│   └── test_segment_CG_96h.csv                # 24-h lookback + 72-h consecutive test targets at CG
└── figures/                                   # Forecast trace plots (Observed vs. RF-10, RF-100, 1D-CNN, LSTM)
```

**Note:** `.h5` and `.pkl` files are desktop Keras/scikit-learn serialization files (including HDF5/optimizer metadata and Python object overhead), whereas Table 3 in the paper reports compiled ESP32-S3 TFLite flatbuffer and `m2cgen` native-C model footprints.

## Usage

Tested with Python 3.12, TensorFlow 2.18.0, Keras 3.7.0, and scikit-learn 1.3.2.

```bash
pip install -r requirements.txt
jupyter notebook Triple-Task-PM-Virtual-Sensor.ipynb
```

## Data Note

A small 96-hour contiguous test segment per station (24 hours of preceding historical `PM2.5` lookback followed by 72 consecutive hourly targets) is included to demonstrate single-channel (`PM2.5`-only) sliding-window inference, non-negative increment reconstruction (`[PM1.0] <= [PM2.5] <= [PM10]`), and time-series forecast tracing. The dataset will be made available upon reasonable request.

## License

MIT License.
