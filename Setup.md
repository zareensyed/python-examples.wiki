- Install libs into specific python installation
  - python3 -m pip list
  - python3 -m pip install boto3
- Docker python common os dependencies
  - debian
    - libsm6 libxext6 libglib2.0-0 libxrender-dev g++ gcc libcurl4-openssl-dev libssl-dev build-essential \
        python2-dev pkg-config libcairo2-dev
- Docker Python multi-stage builds
  - https://pythonspeed.com/articles/multi-stage-docker-python/
