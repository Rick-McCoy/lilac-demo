# LILAC audio demonstrations

Demo page for "LILAC: An Idempotent Neural Speech Codec" (AAAI-27), served at
<https://rick-mccoy.github.io/lilac-demo/>.

- Paper: <https://arxiv.org/abs/2608.05727>
- Code: <https://github.com/Rick-McCoy/lilac-codec>
- Checkpoint: <https://huggingface.co/julianyi1/lilac>

`audio/` holds the ground truth and each codec's output after 1, 10 and 100
decode/re-encode cycles for eight LibriSpeech test-clean clips; `specs/` holds
the matching log-mel spectrograms.

The source audio is from LibriSpeech (Panayotov et al., 2015), licensed
CC BY 4.0. The codec outputs are derived from it and are shared under the same
licence.
