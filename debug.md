```shell

## install sglang
pip install "sglang[all]==0.8.5" \
--find-links https://flashinfer.ai/whl/cu124/torch2.5/flashinfer-python \
-i https://pypi.tuna.tsinghua.edu.cn/simple \
--trusted-host pypi.tuna.tsinghua.edu.cn


## degbug
PYTHONUNBUFFERED=1;all_proxy=socks5://127.0.0.1:7897;CUDA_VISIBLE_DEVICES=0;http_proxy=http://127.0.0.1:7897;https_proxy=http://127.0.0.1:7897;HF_HOME=/mnt/mydisk/models;SER_API_KEY=6298962eda1c3730cb64cde77d1969d8ed890219f0a322992019ae6af7487e18

## download model
export HF_ENDPOINT=https://hf-mirror.com
modelscope download --model iic/Simulation_LLM_google_3B_V2 README.md --local_dir Simulation_LLM_google_3B
modelscope download --model iic/Simulation_LLM_google_3B_V2 --local_dir Simulation_LLM_google_3B
modelscope download --model Qwen/QwQ-32B --local_dir /home/kt/models
modelscope download --model Qwen/Qwen2.5-3B-Instruct --local_dir /home/kt/models/Qwen2.5-3B-Instruct
modelscope download --model Qwen/Qwen3-Next-80B-A3B-Instruct --local_dir /home/kt/models/Qwen3-Next-80B-A3B-Instruct

## download dataset
modelscope download --dataset iic/ZeroSearch_dataset --local_dir ZeroSearch_dataset
huggingface-cli download --repo-type dataset --resume-download sunhaonlp/ZeroSearch_dataset --local-dir ZeroSearch_dataset



huggingface-cli download --resume-download sunhaonlp/Simulation_LLM_google_3B_V2

## train
export HF_HOME=/mnt/mydisk/models

bash train_grpo.sh NUM_GPUS_PER_NODE 2 MODEL_PATH Qwen/Qwen2.5-3B-Instruct DATA_PATH ZeroSearch_dataset TOTAL_STEPS 203 IP http://192.168.1.117:4000/v1/chat/completions SEARCH_MODE simulate_prompt SIMULATION_LLM Simulation_LLM_google_3B START_THRESHOLD 0 END_THRESHOLD 0.5 SEARCH_ENGINE google MAX_TURNS 5 TOPK 5

```


```shell


## download dataset
modelscope download --dataset yamseyoung/wiki-18-e5-index --local_dir /root/autodl-fs/datasets/search-r1
huggingface-cli download --repo-type dataset --resume-download PeterJinGo/wiki-18-e5-index --local-dir /root/autodl-fs/datasets/search-r1

save_path=/root/autodl-fs/datasets/search-r1
python scripts/download.py --save_path /root/autodl-fs/datasets/search-r1
cat $save_path/part_* > $save_path/e5_Flat.index
gzip -d $save_path/wiki-18.jsonl.gz


```