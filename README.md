# Student-GenAI Interaction Analysis

This repository contains the prompts and supplementary materials for the paper:

**"Tracing the Gradient of Enactment: A Dual-Granularity Analysis of Student-GenAI Interaction Patterns"**

*Submitted to EDM 2026*

## Repository Structure

```
├── prompts/
│   ├── learning_intention_bloom.md    # Bloom's Taxonomy classification prompt
│   ├── prompt_pattern.md              # Prompt Pattern classification prompt
│   └── cognitive_presence_coi.md      # CoI Cognitive Presence classification prompt
├── README.md
└── LICENSE
```

## LLM Ensemble

We used three Large Language Models for automated coding:
- **GPT-4o** (OpenAI)
- **Gemini-3-Pro-Preview** (Google)
- **Qwen-MAX** (Alibaba)

Final codes were determined via **Majority Voting** across the three models.

## Coding Framework

| Dimension | Framework | Categories |
|-----------|-----------|------------|
| Learning Intention | Bloom's Taxonomy (Revised) | Remember, Understand, Apply, Analyze, Evaluate, Create |
| Prompt Pattern | White et al. (2023) | 16 patterns in 6 categories |
| Cognitive Presence | Community of Inquiry | Triggering, Exploration, Integration, Resolution |

## Citation

If you use these prompts or find this work helpful, please cite:

```bibtex
@inproceedings{anonymous2026gradient,
  title={Tracing the Gradient of Enactment: A Dual-Granularity Analysis of Student-GenAI Interaction Patterns},
  author={Anonymous},
  booktitle={Proceedings of the 19th International Conference on Educational Data Mining (EDM 2026)},
  year={2026}
}
```

## License

This project is licensed under the MIT License - see the LICENSE file for details.
