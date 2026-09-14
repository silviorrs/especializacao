# Especialização em IA Generativa, LLMs e Agentes Inteligentes — Site Institucional

Site institucional do curso de Especialização em IA Generativa, LLMs e Agentes Inteligentes, ofertado pela UTFPR — Câmpus Londrina, por meio do Departamento de Engenharia Elétrica e Computação (DAEEC-LD).

## Visão geral

- **Tipo**: site estático (HTML5 + CSS3), sem build, sem banco de dados e sem dependências externas.
- **Público**: candidatos, comunidade acadêmica e público em geral.
- **Endereço atual (GitHub Pages)**: https://silviorrs.github.io/especializacao/
- **Endereço institucional (COGETI)**: https://pos-iag.ld.utfpr.edu.br/

## Estrutura do repositório
```
especializacao/
├── index.html        # Página única do site
├── css/
│   └── style.css     # Folha de estilos
└── images/           # Imagens (docentes, logos, selos, fundos)
```

## Instalação local

Pré-requisitos: navegador moderno. Opcional: Python 3 ou Node.js para servir via HTTP.

1. Clone o repositório:

   git clone https://github.com/silviorrs/especializacao.git
   cd especializacao

2. Abra o arquivo `index.html` diretamente no navegador (duplo clique). Funciona por ser site estático, sem chamadas externas.

3. (Recomendado) Sirva via HTTP local para simular o ambiente de produção:

   # com Python
   python -m http.server 8000
   # acesse http://localhost:8000

   # ou com Node.js
   npx serve .

## Publicação

### GitHub Pages (ambiente atual)

O site é publicado automaticamente a partir do branch `main`. Basta enviar as alterações:

git add .
git commit -m "descrição da alteração"
git push origin main

A publicação ocorre em poucos minutos em https://silviorrs.github.io/especializacao/

### Ambiente COGETI (produção institucional)

O deploy no ambiente COGETI é manual: copiar os arquivos estáticos (`index.html`, `css/` e `images/`) para o diretório raiz do subdomínio `pos-iag.ld.utfpr.edu.br`, substituindo a versão anterior.

## Atualização

1. Faça as alterações no código.
2. Teste localmente (ver "Instalação local").
3. Publique (GitHub Pages: `git push`; COGETI: substituição dos arquivos).
4. Valide o endereço público após a publicação.

## Reversão em caso de falha

- **GitHub Pages**: restaure um commit anterior e force o push:

  git log --oneline          # identifique o commit estável
  git revert <hash>          # ou: git checkout <hash> -- .
  git push origin main

- **COGETI**: restaure os arquivos da versão anterior a partir de um backup ou do histórico do Git (`git checkout <hash> -- .` e copie novamente).

Por ser um site estático, a reversão é imediata: basta repor os arquivos da versão anterior.

## Observações técnicas

- Não há arquivos de configuração, variáveis de ambiente ou segredos no repositório.
- Não há dependências gerenciadas (sem `package.json`, sem build).
- As inscrições são feitas por formulário externo (link no site) — não há processamento local.
- Manter o repositório versionado garante a continuidade técnica do site.
