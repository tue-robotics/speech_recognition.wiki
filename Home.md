**Linux Automatic Speech Recognition (LASeR)** is a software package being developed by the TechUnited@Home team to provide to its robots with the ability to communicate with humans through the medium of speech. 

This wiki describes the complete architecture of LASeR along with the instructions on how one can build a customized speech recognition model and interface it with ROS.

The current build of LASeR uses [Kaldi-ASR](http://kaldi-asr.org/) as its primary automatic speech recognition (ASR) library transitioning from [DragonFly](https://github.com/t4ngo/dragonfly) and [Julius](https://github.com/julius-speech/julius) which were used with the robots AMIGO and HERO respectively.

At https://voice.mozilla.org/en/datasets, an open and publicly available dataset of voices is available for training purposes. 

# Contents
<!--ts-->
   * [Installation](#installation)
      * [Recommended Installation](#recommended-installation)
      * [Standalone Installation](#standalone-installation)
      * [Isolated Installation](#isolated-installation)
   * [Dependency](#dependency)
<!--te-->


# Installation
This section describes the possible ways of installing LASeR and testing it with a simple isolated word recognition system.

## Recommended Installation
### Using ```tue-get```

## Standalone Installation
In this method, the repository needs to be cloned and built manually ensuring all dependencies are met.
### Prerequisites
- Ubuntu 16.04 LTS
- ```git``` 

### Procedure
```
cd
git clone --depth=1 https://github.com/tue-robotics/speech_recognition.git laser 
cd laser
sudo ./install.bash --complete 
```

## Isolated Installation
This method installs LASeR in an isolated environment, not affecting the host computer's current environment.

### Prerequisites
- Ubuntu 16.04 LTS
- ROS Kinetic
- ```git``` 

### Procedure
```
cd
git clone https://github.com/kaldi-asr/kaldi.git kaldi-trunk --origin golden
cd kaldi-trunk/tools/
make
cd ../src
./configure
make
```

After the installation, the example scripts should be in egs/

More detailed information about the [examples](http://kaldi-asr.org/doc/examples.html), included with the installation can be found on: [Tutorial](http://kaldi-asr.org/doc/tutorial_running.html).

The procedure of building an exemplary project: [Digits](http://kaldi-asr.org/doc/kaldi_for_dummies.html#kaldi_for_dummies_project).

Info about how to prepare data: [Data preparation](http://kaldi-asr.org/doc/data_prep.html).