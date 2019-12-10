## 0.12 수정사항

[ML-Agents Beta 0.12.0](https://github.com/Unity-Technologies/ml-agents/releases/tag/0.12.0)

### 주요 변경 사항

- 텐서플로 2.0.0이 tf.compat.v1 인터페이스를 통해 지원됩니다 ([#2665](https://github.com/Unity-Technologies/ml-agents/pull/2665))
- 에이전트의 벡터 관측이 ISensor interface를 통해 제공됩니다 ([#2813](https://github.com/Unity-Technologies/ml-agents/pull/2813))
    - 이전 버전의 데모 기록은 0.12.0과 호환되지 않습니다
- 커스텀 관측, 행동, 문자 관측, 문자 행동이 삭제되었습니다 ([#2839](https://github.com/Unity-Technologies/ml-agents/pull/2839))
- 레이캐스트와 스피어캐스트 관측이 RayPerceptionSensor를 통해 제공되고, 에이전트에 RayPerceptionSensorComponent3D를 추가하여 설정할 수 있습니다. 자세한 내용을 보고 싶으시면 [변경 가이드](https://github.com/Unity-Technologies/ml-agents/blob/master/docs/Migrating.md)를 확인하세요. ([#2874](https://github.com/Unity-Technologies/ml-agents/pull/2874))
    - RayPerceptionSensor에 레이캐스트와 스피어캐스트를 선택하거나, 더 나은 디버그 디스플레이의 등의 다양한 옵션이 추가되었습니다.
    - RayPerception3D와 RayPerception2D는 다음 업데이트에서 삭제될 예정입니다.
- 0.11.0에서 0.12.0으로 변환하는 [변경 가이드](https://github.com/Unity-Technologies/ml-agents/blob/master/docs/Migrating.md)를 확인하세요.

### 사소한 수정 및 향상

- 

A bug in how RayPerception3D used the vertical offset parameters was fixed. This may cause a behavior change in your observations; see the Migration Guide for more details. (#2823)
A bug which swapped the height and width dimensions in visual observation was fixed. (#2919)
Memories and previous actions are no longer passed between the environment and the trainer. These are now saved by the trainer and at inference. This affects the low-level API but existing models are still compatible. (#2795, #2913)
Unity Inference Engine (Barracuda) was upgraded to 0.3.2, and it is now installed via the Unity Package Manager. Please see the Barracuda release notes for the list of changes.
An issue with setting num_batches_per_epoch past the number of batches in the buffer while using recurrent and BC was fixed (#2965)
Addressed an issue with setting pretraining steps to 0 (continuous pretraining) (#2977)
