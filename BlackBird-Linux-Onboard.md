## Getting Started

### Prerequisites
- At least 1024 MB RAM
- Python 3.5+
- pip 9.0.1+
- git

Requirements for running BlackBird on Linux are minimal. However, please note...
- It is recommended that you develop with a CUDA-capable GPU, with `tensorflow-gpu` installed. This is not a requirement, but you may find that large networks take a long time to run in the default version of `tensorflow`. You can find help getting the prerequisites working in Ubuntu [here](https://www.tensorflow.org/install/install_linux#nvidia_requirements_to_run_tensorflow_with_gpu_support).
- **Compatibility with Python 2.x is not guaranteed, nor is it tested for.** It is strongly recommended that you develop in Python 3.5+. Should you be interested in incorporating backwards compatibility into BlackBird, please consult one of the project managers ([jordan-singer](https://www.github.com/jordan-singer), [kevdog25](https://www.github.com/kevdog25)).

### Setup Steps

1. Clone the master repository
   1. `git clone https://www.github.com/jordan-singer/BlackBird`
   1. `cd BlackBird`
1. Set up a virtual environment
   1. `pip install virtualenv`
   1. `python -m virtualenv BlackBirdEnvironment`
   1. `source BlackBirdEnvironment/bin/activate`
   2. `pip install -r requirements.txt`