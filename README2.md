# RVC WebUI 설치 가이드 (uv + Linux 서버)

## 1단계: Python 가상환경 생성 (uv)

```bash
cd /home/pps-nipa/NIQ/fish/side/idol/Retrieval-based-Voice-Conversion-WebUI

# Python 3.10 가상환경 생성 (numba==0.56.4, llvmlite==0.39.0이 3.10까지만 지원)
uv venv --python 3.10
source .venv/bin/activate
```

## 2단계: PyTorch 설치 (CUDA 11.8)

```bash
uv pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

## 3단계: omegaconf 선설치 (메타데이터 호환 문제 우회)

`fairseq==0.12.2`가 요구하는 `omegaconf<2.1` 버전들의 메타데이터에 PEP 440 위반이 있어
최신 pip/uv에서 설치가 거부됩니다. `--legacy-setup-py` 등으로도 우회가 안 되므로,
소스에서 직접 설치합니다.

```bash
uv pip install "omegaconf==2.0.6" --no-binary omegaconf
```

위 방법이 실패할 경우 pip를 다운그레이드하여 설치:

```bash
uv pip install "pip<24.1"
pip install omegaconf==2.0.6
```

## 4단계: RVC 의존성 설치

```bash
uv pip install -r requirements.txt
```

## 5단계: 사전 학습 모델 다운로드

```bash
# Hubert 기반 음향 모델 (필수)
wget https://huggingface.co/lj1995/VoiceConversionWebUI/resolve/main/hubert_base.pt \
  -O assets/hubert/hubert_base.pt

# RMVPE 피치 추출 모델 (필수 추천)
wget https://huggingface.co/lj1995/VoiceConversionWebUI/resolve/main/rmvpe.pt \
  -O assets/rmvpe/rmvpe.pt
```

## 6단계: 서버 실행 및 외부 접속

GUI가 없는 리눅스 서버이므로, 로컬 PC 브라우저에서 접속할 수 있도록
`--listen` 플래그를 추가합니다.

```bash
python infer-web.py --listen --port 7865
```
