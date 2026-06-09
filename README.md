# Croelyn t500-arm Docker Image

This repository contains the split parts of the Docker image `t500-arm:latest` (~3.76 GB).

## Reconstructing the Image

To merge the split parts and load the docker image, follow these steps:

1. Clone this repository:
   ```bash
   git clone https://github.com/bathri06vishal/Croelyn_t500ARM.git
   cd Croelyn_t500ARM
   ```

2. Reassemble the split files back into the original tar archive:
   ```bash
   cat t500-arm-latest.tar.*.part > t500-arm-latest.tar
   ```

3. Load the image into Docker:
   ```bash
   docker load -i t500-arm-latest.tar
   ```

Once loaded, you can run the image as usual.
