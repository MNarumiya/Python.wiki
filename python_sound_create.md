Pythonで音を作ってみようというページ
## numpyとscipyで作る
### sin波の書き出し
サンプルコード

```
import numpy as np
from scipy.io import wavfile

# コマンドライン引数用
import sys


def create_sin_sound():
    args = sys.argv

    if (len(args) < 1):
        print("input: python create_sin.py frequency")
        return

    frequency = int(args[1])  # 生成するサイン波の周波数
    seconds = 1.0      # 生成する音の秒数
    rate = 44100       # 出力する wav ファイルのサンプリング周波数

    phases = np.cumsum(2.0 * np.pi * frequency / rate * np.ones(int(rate * seconds)))


    wave = np.sin(phases) # -1.0 〜 1.0 の値の矩形波

    # 16bit の wav ファイルに書き出す
    wave = (wave * float(2 ** 15 - 1)).astype(np.int16)  # 値域を 16bit にする
    wavfile.write("sin"+str(frequency)+".wav", rate, wave)

if __name__ == '__main__':
    create_sin_sound()

```

## synthesizerを使う
synthesizerを使うと少し簡単に音を作れる？

### インストール
まず、インストール

```
pip install synthesizer
```

### sin波の書き出し
サンプルコード

```
from synthesizer import Synthesizer, Waveform, Writer

# コマンドライン引数用
import sys

def create_sin_sound():
    args = sys.argv

    if (len(args) < 1):
        print("input: python create_sin_syn.py frequency")
        return

    # ここの説明は 音作り を参照
    synth = Synthesizer(osc1_waveform=Waveform.sine, osc1_volume=1.0, use_osc2=False)
    # 一定音程の波形を生成する
    wave = synth.generate_constant_wave(frequency=int(args[1]), length=1.0)
    
    # オーディオファイル出力用クラス
    writer = Writer()
    writer.write_wave("sine.wav", wave)

if __name__ == '__main__':
    create_sin_sound()

```

## 参考
- [Python で音楽を作って楽しもう Qita](https://qiita.com/yura/items/e5c6e9527215e0e0524a)