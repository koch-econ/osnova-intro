# Проект osnova-intro

## Форматы файлов

```bash
pandoc -s -o ducument.docx  notebook.ipynb
pandoc -s -o index.html ducument.docx  
```
* JSON
* YAML
* CSV
* XML
* HTML
* CCS
* Mardown
* Mermaid

```mermaid
graph TD
    A[Start] --> B{Are there local changes?}
    
    %% Branch: Changes exist
    B -- Yes --> C[git add .]
    C --> D[git commit -m ''message'']
    D --> E[git pull origin main<br/>--rebase]
    E --> F{Conflicts during rebase?}
    
    F -- Yes --> G[Resolve conflicts manually]
    G --> H[git rebase --continue]
    H --> I{All commits applied?}
    I -- No --> E
    I -- Yes --> J[git push origin feature-branch]
    
    F -- No --> K[git push origin feature-branch]
    
    %% Branch: No changes
    B -- No --> L[git checkout main]
    L --> M[git pull origin main]
    M --> N[git checkout -b feature/new-task]
    N --> O[Develop new functionality]
    O --> P{Task completed?}
    P -- No --> O
    P -- Yes --> Q[git add . && git commit -m ''feat: task description'']
    Q --> R[git push origin feature/new-task]
    
    %% Common final steps
    R --> S[Create Pull Request / Merge Request]
    S --> T{CI/CD Check and Code Review}
    T -- Success --> U[Merge into main/dev]
    U --> V[Delete feature/* branch]
    V --> W[End of cycle]
    
    T -- Failure --> X[Make fixes]
    X --> Y[git commit & git push]
    Y --> T

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style W fill:#ccf,stroke:#333,stroke-width:2px
    style S fill:#ff9,stroke:#333,stroke-width:2px
    style U fill:#9c9,stroke:#333,stroke-width:2px
```
