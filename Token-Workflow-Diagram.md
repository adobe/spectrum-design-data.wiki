A diagram showing how design tokens are created and distributed for [Spectrum](https://spectrum.adobe.com), Adobe's design system.

```mermaid
flowchart TD
    A[<a href='https://figma.com'>Figma</a>] -->|<a href='https://tokens.studio/'>Tokens Studio Plugin</a>| B[<a href='https://github.com/adobe/spectrum-tokens-studio-data'>Tokens Studio Data Git Repo</a>]
    B -->|Automated Pull Request| C[<a href='https://github.com/adobe/spectrum-tokens'>Spectrum Tokens Git Repo</a>]
    C -->D[<a href='https://www.npmjs.com/package/@adobe/spectrum-tokens'>NPM Package</a>]
    D -->E["iOS (internal)"]
    D -->|CSS Custom Properties|F[<a href='https://github.com/adobe/spectrum-css'>Spectrum CSS</a>]
    F -->G[<a href='https://opensource.adobe.com/spectrum-web-components/'>Spectrum Web Components]
    D -->H["Drover (internal)"]
    A -->|Design Sync Meetings|I[<a href='https://react-spectrum.adobe.com/react-spectrum/'>React Spectrum</a>]
```

The work with Spectrum is slightly different.

```mermaid
flowchart TD
    A[<a href='https://figma.com'>Figma</a>] -->|<a href='https://tokens.studio/'>Tokens Studio Plugin</a>| B[<a href='https://github.com/adobe/spectrum-tokens-studio-data'>Tokens Studio Data Git Repo</a>]
    B -->|Automated Pull Request| C[<a href='https://github.com/adobe/spectrum-tokens'>Spectrum Tokens Git Repo</a>]
    C -->D[<a href='https://www.npmjs.com/package/@adobe/spectrum-tokens'>NPM Package</a>]
    D -->E["iOS (internal)"]
    D -->|CSS Custom Properties|F[<a href='https://github.com/adobe/spectrum-css'>Spectrum CSS</a>]
    F -->G[<a href='https://opensource.adobe.com/spectrum-web-components/'>Spectrum Web Components]
    D -->H["Drover (internal)"]
    D -->I[<a href='https://react-spectrum.adobe.com/react-spectrum/'>React Spectrum</a>]
    D -->J["Qt (internal)"]
```