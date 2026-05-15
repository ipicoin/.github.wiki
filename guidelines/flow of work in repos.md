### Community-driven coding of [[opSor]] society




---
#### standar branches workflow inside repository

  

```mermaid

flowchart LR
	A@{ shape: cyl, label: "main" }
	B@{ shape: notch-rect, label: "developement" }
	C@{ shape: notch-rect, label: "revision" }
	D@{ shape: notch-rect, label: "testing" }
	E@{ shape: docs, label: "releasing" }
	A-->B;
	B-->C;
	C-->D;
	D-->E;
	E-->A;

```

--- 
#### branches workflow including rejects exceptions that requires further improovements

  

```mermaid

flowchart LR
	A@{ shape: cyl, label: "main" }
	B@{ shape: notch-rect, label: "developement" }
	C@{ shape: notch-rect, label: "revision" }
	D@{ shape: notch-rect, label: "testing" }
	E@{ shape: docs, label: "releasing" }
	A-->B;
	B-->C;
	C-->D;
	D-->E;
	E-->A;
	C-.->B;
	D-.->B;
	E-.->B;

```

---

#### full branches workflow with detailed description without exceptions

  

```mermaid
  

flowchart TD
	A@{ shape: cyl, label: "main" }
	B@{ shape: notch-rect, label: "developement" }
	C@{ shape: notch-rect, label: "revision" }
	D@{ shape: notch-rect, label: "testing" }
	E@{ shape: docs, label: "releasing" }
	A-- pooling to work on contributions -->B;
	B-- pushing to check code -->C;
	C-- tests after approvals -->D;
	D-- throw to release builds -->E;
	E-- loop back to main -->A;

```

---



---


> TODO: explanation of conceptual area of basic knowledge about opSor
> - https://en.wikipedia.org/wiki/Git
> - https://en.wikipedia.org/wiki/GitHub
> - https://en.wikipedia.org/wiki/Gitea
> - https://en.wikipedia.org/wiki/Collaborative_development_environment
> - https://en.wikipedia.org/wiki/Time_management#Implementation_of_goals
> - https://en.wikipedia.org/wiki/Free_and_open-source_software
> - https://en.wikipedia.org/wiki/Open-source_license
> - https://en.wikipedia.org/wiki/The_Open_Source_Definition
