# EduCS-eval

EduCS-eval 用于评测英语教学场景中的中英混读和音标发音。每行有四列，以 `|` 分隔，依次为样本 ID、参考音频文本、参考音频路径和待合成文本。

| 测试内容 | 清单 | 句数 |
| --- | --- | ---: |
| 中英混读 | `educs.lst` | 1439 |
| 音标发音（IPA） | `educs_ipa.lst` / `educs_ipa_100.lst` | 697 / 100 |
| 音标发音（CosyVoice3 CMU） | `educs_ipa_cmu.lst` / `educs_ipa_100_cmu.lst` | 697 / 100 |
| 音标发音（OmniVoice CMU） | `educs_ipa_cmu_omnivoice.lst` / `educs_ipa_100_cmu_omnivoice.lst` | 697 / 100 |

三种音标格式共用样本 ID 和参考音频，三个 100 句子集也逐条对应。

`educs.lst` 使用 Paraformer-zh 转写合成语音，识别模型的选择参考 [Seed-TTS-Eval](https://github.com/BytedanceSpeech/seed-tts-eval)。EduCS 计算混合错误率时，中文按字、英文按完整单词计数，最终 WER 为各句错误率的算术平均值。
