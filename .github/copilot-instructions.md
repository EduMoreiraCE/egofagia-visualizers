# Instruções do Projeto – Egofagia

Siga integralmente as regras definidas em `agents.md` na raiz do repositório.

## Resumo Operacional
- **Idioma:** Responda sempre em português do Brasil, de forma direta, técnica e colaborativa.
- **Scripts de visualizer:** Arquivo único `.py` por faixa, sem `bpy.ops` quando possível, com loop fechado (8 s).
- **Segurança no Blender:**
  - NUNCA abra ou carregue outro arquivo `.blend` sem autorização expressa do usuário (`open_mainfile` proibido).
  - Em caso de erro, pare imediatamente, mostre o log e peça permissão antes de tentar corrigir.
- **Preservação de Versão (Golden State):**
  - Estados aprovados pelo usuário são congelados; novas iterações devem ser criadas em árvore/versão paralela.
  - Ajustes finos devem alterar apenas 1 variável por vez.
- **Consentimento e Câmera:**
  - Não modifique nós, objetos, materiais ou rode renders sem autorização prévia.
  - NUNCA altere resolução, enquadramento, focal length ou posição/rotação da câmera.
