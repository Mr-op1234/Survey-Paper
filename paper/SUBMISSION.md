# IEM-ICDC 2027 submission notes

Source: https://www.iemicdc.org/papers and https://easychair.org/cfp/iem-icdc2027 (checked December 2026).

## Track
Track 4: VR/AR, Image Processing and NLP

Topics this survey fits:
- Computational Linguistics & NLP Dialog Systems
- Graph, deep-learning-based methods of NLP and IR
- Opinion, personality and emotion detection in social media (stance instability)
- Information Extraction, Retrieval (QA)

## Format
- Springer conference proceedings, LaTeX class `llncs` (the template linked from the call for papers), bibliography style `splncs04`
- Published in Lecture Notes in Networks and Systems
- At least 10 pages; short papers are not accepted
- English only; original work, not under review elsewhere
- Submit through EasyChair: https://easychair.org/conferences/?conf=iemicdc2027

## Dates
| Step | Date |
|---|---|
| Full paper submission | 31 December 2026 |
| Acceptance notification | 4 February 2027 |
| Registration | 10 February 2027 |
| Camera-ready | 20 February 2027 |
| Conference (Kolkata) | 17-19 March 2027 |

Contact: icdc@iem.edu.in

## Author
Unman Chaudhuri, Department of Computer Science and Engineering, Institute of Engineering & Management, Kolkata, India

## Building
`main.tex` needs the `booktabs` and `url` packages. MiKTeX installs them on request; Overleaf has both.

```
pdflatex main
bibtex main
pdflatex main
pdflatex main
```
