# EduCS-eval

[中文](#中文) · [English](#english)

## 中文

EduCS-eval 用于评测英语教学场景中的中英混读和音标发音。每行有四列，以 `|` 分隔，依次为样本 ID、参考音频文本、参考音频路径和待合成文本。

| 测试内容 | 清单 | 句数 |
| --- | --- | ---: |
| 中英混读 | `educs.lst` | 1439 |
| 音标发音（IPA） | `educs_ipa.lst` / `educs_ipa_100.lst` | 697 / 100 |
| 音标发音（CosyVoice3 CMU） | `educs_ipa_cmu.lst` / `educs_ipa_100_cmu.lst` | 697 / 100 |
| 音标发音（OmniVoice CMU） | `educs_ipa_cmu_omnivoice.lst` / `educs_ipa_100_cmu_omnivoice.lst` | 697 / 100 |

三种音标格式共用样本 ID 和参考音频，三个 100 句子集也逐条对应。

`educs.lst` 使用 Paraformer-zh 转写合成语音，识别模型的选择参考 [Seed-TTS-Eval](https://github.com/BytedanceSpeech/seed-tts-eval)。EduCS 计算混合错误率时，中文按字、英文按完整单词计数，最终 WER 为各句错误率的算术平均值。

## English

EduCS-eval tests how well text-to-speech systems switch between Mandarin and English and pronounce phonetic transcriptions in English lessons. Each line in a manifest contains four pipe-delimited fields in the order shown below.

```text
utterance_id|prompt_transcript|prompt_wav_path|text_to_synthesize
```

| Task or input format | Full set | 100-utterance subset |
| --- | --- | --- |
| Mandarin–English code-switching | `educs.lst` (1,439) | — |
| Pronunciation with IPA | `educs_ipa.lst` (697) | `educs_ipa_100.lst` |
| Pronunciation with CosyVoice3 CMU notation | `educs_ipa_cmu.lst` (697) | `educs_ipa_100_cmu.lst` |
| Pronunciation with OmniVoice CMU notation | `educs_ipa_cmu_omnivoice.lst` (697) | `educs_ipa_100_cmu_omnivoice.lst` |

The three pronunciation formats share utterance IDs and prompt recordings. Their 100-utterance subsets contain the same examples, so outputs can be compared by ID.

For `educs.lst`, EduCS uses Paraformer-zh to transcribe synthesized speech, following the ASR model choice in [Seed-TTS-Eval](https://github.com/BytedanceSpeech/seed-tts-eval). To score code-switching, EduCS counts each Chinese character and each whole English word as one token. The reported WER is the arithmetic mean of the per-utterance error rates.
