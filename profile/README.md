# OnDevice Med AI

We build medical AI that runs on people's own devices. The first product is an app that helps patients keep their medical reports, read the values in them and follow them over time. Reports are processed on the device, not in the cloud.

The app is in early development and its code is not public yet. The research and the packages behind it are here, and you can use, check and improve them.

## Repositories

| Role | Repository | What it is for | Status |
| --- | --- | --- | --- |
| **Rules** | [methodology](https://github.com/ondevice-med-ai/methodology) | The rules, formats and `bench` command shared by all our benchmarks | v0.2.0 |
| **Benchmark** | [bench-lab-reports](https://github.com/ondevice-med-ai/bench-lab-reports) | Compares ways to read a laboratory report on an ordinary laptop | First results published; next dataset in design |
| **Benchmark** | [bench-dictation](https://github.com/ondevice-med-ai/bench-dictation) | Compares speech recognition models that write down medical dictation on an ordinary computer | Open to new models |
| **Package** | [lab-reader](https://github.com/ondevice-med-ai/lab-reader) | Reads the results printed in a PDF report and marks the rows to check | v0.2.0 |
| **Package** | [lab-normaliser](https://github.com/ondevice-med-ai/lab-normaliser) | Recognises the same lab test under different names, or abstains | v0.2.0 |
| **Package** | [dicom-viewer](https://github.com/ondevice-med-ai/dicom-viewer) | Will show medical images (DICOM) in 2D and 3D | Specification ready, looking for someone to build it |

## From a result to the app

1. **A benchmark compares** models and methods on the same synthetic data. The app never installs a benchmark.
2. **A package holds the code** that the app needs, when it is more than a model and its settings. Each package has its own tests.
3. **The app installs one exact version,** chosen by the maintainer. A merged pull request does not change the app by itself.

## Where to start

| You want to… | Go to |
| --- | --- |
| Tell us which reading errors matter most to a clinician, or which reports look unrealistic | [bench-lab-reports](https://github.com/ondevice-med-ai/bench-lab-reports#contribute) |
| Report a PDF layout that is read badly | [lab-reader](https://github.com/ondevice-med-ai/lab-reader#contribute) |
| Report a lab test that is missing or confused with another | [lab-normaliser](https://github.com/ondevice-med-ai/lab-normaliser#report-a-problem) |
| Propose a synthetic report or a study on photos, new layouts or other languages | [bench-lab-reports](https://github.com/ondevice-med-ai/bench-lab-reports/blob/main/TASK.md#open-questions) |
| Compare your speech recognition model with a baseline | [bench-dictation](https://github.com/ondevice-med-ai/bench-dictation#add-your-model) |
| Record invented dictations in your own accent | [bench-dictation](https://github.com/ondevice-med-ai/bench-dictation/blob/main/AGENTS.md#record-the-same-texts-with-another-accent) |
| Build the medical image viewer | [dicom-viewer](https://github.com/ondevice-med-ai/dicom-viewer#contribute) |
| Understand how we compare methods | [methodology](https://github.com/ondevice-med-ai/methodology/blob/main/RULES.md) |
| Report a security problem or exposed personal data | [Security policy](https://github.com/ondevice-med-ai/.github/blob/main/SECURITY.md) |

**Never send patient data,** not even anonymised. We work only with synthetic data.

Questions or ideas: [matteo.lai.97@gmail.com](mailto:matteo.lai.97@gmail.com).

---

This is research, not a medical device and not medical advice. Each repository states its licence.
