Using this with oobabooga's text generation is very similar to the existing [LLaMa model guide](https://github.com/oobabooga/text-generation-webui/wiki/LLaMA-model). Remember that this is only supported on Linux.

# Installation

### Step 0: Install the ROCm stack

This will be different depending on your linux distro.

#### Arch Linux

For Arch Linux and distros based on it, install the [opencl-amd](https://aur.archlinux.org/packages/opencl-amd) and [opencl-amd-dev](https://aur.archlinux.org/packages/opencl-amd-dev) packages from the AUR. Despite its name, it comes with the whole ROCm stack, which includes OpenCL.

#### Ubuntu, RHEL and SUSE

_Note: I have not tested on these distros._

Follow the official AMD ROCm installation instructions found [here](https://docs.amd.com/bundle/ROCm-Installation-Guide-v5.4.3/page/How_to_Install_ROCm.html).

### Step 1: Install Text Generation Web UI

Follow the instructions found on the [main page](https://github.com/oobabooga/text-generation-webui) of it.

If using the latest pytorch (2.0.0 as of writing) does not work at the end of this guide, uninstall it and install this older version (1.13.1) instead:
```
pip install torch==1.13.1+rocm5.2 torchvision==0.14.1+rocm5.2 torchaudio==0.13.1 --extra-index-url https://download.pytorch.org/whl/rocm5.2
```

### Step 2: Install GPTQ-For-LLaMA-ROCm

Clone this repository inside a "repositories" folder at the root of Text Generation.
```bash
mkdir repositories
cd repositories
git clone https://github.com/WapaMario63/GPTQ-for-LLaMa-ROCm -b rocm
# Folder needs to be renamed to match the original repository as that is what text generation looks for.
mv GPTQ-for-LLaMa-ROCM GPTQ-for-LLaMa
cd GPTQ-for-LLaMa
python setup_rocm.py install
```
### Step 3: Get the models.

Here are some links for ready to use 4bit models you can use:
* Stock LLaMa without groupsize: https://github.com/oobabooga/text-generation-webui/pull/530#issuecomment-1483891617
* Stock LLaMa with groupsize: https://github.com/oobabooga/text-generation-webui/pull/530#issuecomment-1483941105
* Alpaca 13b with groupsize: https://huggingface.co/elinas/alpaca-13b-lora-int4
* gpt4-x-alpaca 13b with groupsize: https://huggingface.co/anon8231489123/gpt4-x-alpaca-13b-native-4bit-128g
    * Only download model weight that ends in 'cuda'!
    * You might need to rename the folder to start with 'alpaca'.

### Step 4: Run Text Generation
If the model does not use groupsize:
```
python server.py --model <model-folder-name> --wbits 4 
```
If the model does use groupsize:
```
python server.py --model <model-folder-name> --wbits 4 --groupsize 128
```

That is it, enjoy!
***
## CPU Offloading

`--auto-devices` to automatically offload model layers does not work with GPTQ-For-LLaMA, use `--pre_layer <number>` instead. Replace the number with how many model layers you want to use use on your GPU, the rest will get offloaded to CPU RAM. So the command goes like this:
```
python server.py --model <model-folder-name> --wbits 4 --groupsize 128 --per_layer <number>
```
Here are how many layers each model has:

| Model (4bit) (128g) | Total Layers | 
| --------------------| ------------ | 
| llama-30b           |  60          | 
| llama-13b           |  40          |
