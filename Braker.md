## braker prerequisite
Create a conda environment and get all the dependencies installed in the environment following the [instruction](https://github.com/Gaius-Augustus/BRAKER#perl-pipeline-dependencies)
```bash
conda create -n braker
conda activate braker
# install all the perl modules
# I kept failing to get this one
cpanm Logger::Simple # The log says permission deny to create /localhome/path/to/perl5/Logger
# The server system is /home/, not /localhome/ so specify the home directory when installing Logger
cpanm -l /home/jyu28 Logger::Simple
```
