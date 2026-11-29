# Mentoria Elite

Plataforma de mentoria com inscrição de alunos, área do aluno (cronômetro, edital verticalizado, metas, anotações), banco de questões com "tesourinha" e painel do mentor com extrator de questões a partir de **PDF**. É um site estático: sem build, sem servidor.

## Estrutura

```
index.html              páginas e telas
css/styles.css          estilos e animações
js/app.js               lógica da aplicação
js/config.js            configuração (Firebase, modelo Gemini)
js/store-local.js       modo local (localStorage)
js/store-firebase.js    modo nuvem (Firestore + Authentication)
js/pdf-extractor.js     leitura de PDF, OCR, parser de questões, IA opcional
firestore.rules         regras de segurança do Firestore
.github/workflows       publicação automática no GitHub Pages
```

## Rodar no seu computador

Os módulos JavaScript não funcionam com duplo clique no arquivo. Use um servidor local:

```bash
python3 -m http.server 8000
```

Abra http://localhost:8000.

## Publicar no GitHub Pages

1. Crie um repositório e envie estes arquivos (`git init`, `git add .`, `git commit`, `git push`).
2. Em **Settings > Pages**, escolha **Source: GitHub Actions**.
3. Cada push na branch `main` publica o site.

## Modos de dados

**Modo local (padrão):** nada a configurar. Os dados ficam no navegador de quem usa, então servem para testar. No primeiro acesso ao Painel do Mentor, o e-mail e a senha digitados viram o login daquele navegador. Para redefinir, apague a chave `mentoria-elite:mentor_auth` no localStorage.

**Modo nuvem (Firebase):** para alunos e mentor compartilharem os mesmos dados.

1. Crie um projeto no Firebase e um banco Firestore.
2. Em Authentication, ative **Anônimo** e **E-mail/senha**, e crie o usuário do mentor.
3. Copie a configuração do app Web para `FIREBASE_CONFIG` em `js/config.js`.
4. Cole `firestore.rules` em Firestore > Regras, trocando `mentor@seudominio.com` pelo e-mail do mentor, e publique.

A `apiKey` do Firebase pode ficar no repositório; quem protege os dados são as regras. Cada aluno é guardado com ID derivado do e-mail (SHA-256), então só acessa a ficha quem sabe o e-mail cadastrado.

## Extrator de questões (PDF)

No Painel do Mentor, aba **Extrator de Questões (PDF)**:

1. Envie o PDF da prova. A leitura acontece no navegador; o arquivo não vai para servidor nenhum.
2. Informe disciplina e banca padrão, que são aplicadas às questões extraídas.
3. Confira a prévia, ajuste o gabarito onde faltar e salve no banco.

O parser reconhece "Questão 1" ou "1.", alternativas A–E, questões Certo/Errado, gabarito na própria questão e gabarito em lista no fim da prova, e lida com páginas em duas colunas. Opções:

- **OCR:** para PDFs escaneados (imagem). Mais lento.
- **IA (Gemini):** estrutura as questões com mais precisão e resolve as que estão sem gabarito. Exige chave de API própria, guardada só no navegador do mentor. O texto do PDF é enviado ao Google nesse modo.

Provas com layout muito irregular podem exigir revisão na prévia.

## Privacidade

O sistema guarda nome, e-mail e WhatsApp de alunos. Se for usar com pessoas reais, use o modo nuvem com as regras deste repositório e informe os alunos sobre o uso dos dados (LGPD).
