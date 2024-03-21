A diagram showing how design tokens are created and distributed for [Spectrum](https://spectrum.adobe.com), Adobe's design system.

```mermaid
flowchart TD
    A[<a href='https://figma.com' target='_blank'>Figma</a>] -->|Tokens Studio Plugin| B[<a href='https://github.com/adobe/spectrum-tokens-studio-data' target='_blank'>Tokens Studio Data Git Repo</a>]
    B -->|Automated Pull Request| C[<a href='https://github.com/adobe/spectrum-tokens' target='_blank'>Spectrum Tokens Git Repo</a>]
    C -->D[<a href='https://www.npmjs.com/package/@adobe/spectrum-tokens' target='_blank'>NPM Package</a>]
    D -->E[iOS]
    D -->|CSS Custom Properties|F[<a href='https://github.com/adobe/spectrum-css' target='_blank'>Spectrum CSS</a>]
    F -->G[<a href='https://opensource.adobe.com/spectrum-web-components/' target='_blank'>Spectrum Web Components]
    D -->H[Drover]
    A -->|Design Sync Meetings|I[<a href='https://react-spectrum.adobe.com/react-spectrum/' target='_blank'>React Spectrum</a>]
```