A diagram showing how design tokens are created and distributed for [Spectrum](https://spectrum.adobe.com), Adobe's design system.

```mermaid
flowchart TD
    A[Figma] -->|Tokens Studio Plugin| B[Tokens Studio Data Git Repo]
    B -->|Automated Pull Request| C[Spectrum Tokens Git Repo]
    C -->D[NPM Package]
    D -->E[iOS]
    D -->|CSS Custom Properties|F[Spectrum CSS]
    F -->G[Spectrum Web Components]
    D -->H[Drover]
    A -->|Design Sync Meetings|I[React Spectrum]
```