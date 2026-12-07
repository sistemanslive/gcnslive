# GC Ranch Sorting — Web Overlay 3D (Versão Final)

## Arquivos do Pacote
- `index.html`: Painel de controle web com 15 kits de layout 3D, efeitos de entrada e saída 3D, seleção de fontes, cores e regra automática de nomes.
- `overlay.html`: Tela transparente do GC para o OBS Studio exibindo exclusivamente o **número da passada** e os **dois competidores**.
- `INSTRUCOES.md`: Este guia de uso.

## Regra de Exibição dos Nomes
- O GC exibe somente o **número da passada** e os **dois competidores**.
- Por padrão (**Modo Inteligente**), puxa o **1º e o 2º nome**; quando o nome for longo (acima do limite escolhido no painel), puxa automaticamente o **1º e o último nome** para nunca quebrar linha no GC.

## Como atualizar no GitHub Pages
1. Extraia os 3 arquivos deste ZIP.
2. No repositório `sistemanslive/gcnslive`, clique em **Add file** > **Upload files**, arraste os novos `index.html`, `overlay.html` e `INSTRUCOES.md` e clique em **Commit changes**.
3. Atualize o painel e a fonte de navegador no OBS.
