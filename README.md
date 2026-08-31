# Desafio de Cibersegurança — Conscientização sobre Phishing

Projeto de entrega do desafio prático de **phishing** (engenharia social), realizado em ambiente controlado e isolado após as vídeo-aulas do curso.

O objetivo desta entrega é documentar o que foi observado no laboratório e registrar as **lições defensivas**: como uma página falsa coleta dados de formulário e como uma pessoa (ou uma equipe) pode reconhecer e reduzir esse risco.

> **Aviso:** este repositório descreve um exercício acadêmico já executado pelo autor. Não contém procedimento para reproduzir coleta de credenciais, clonagem de sites ou qualquer uso ofensivo. Credenciais reais nunca devem ser usadas em laboratório.

---

## Objetivo

- Compreender, em alto nível, o que é um ataque de phishing baseado em página de login falsa.
- Registrar a evidência obtida no laboratório (captura de campos de um formulário de teste).
- Relacionar o resultado com práticas de defesa e conscientização.

## Ambiente do laboratório

| Item | Uso no exercício |
| --- | --- |
| Kali Linux | Sistema do laboratório, em máquina isolada da rede pública |
| Social-Engineer Toolkit (SET) | Ferramenta educacional usada na aula para demonstrar coleta de dados de formulário |
| Página de teste | Formulário semelhante a um login conhecido, acessado apenas na rede local do lab |
| Credenciais | Dados **fictícios** (`passwd` como senha de teste) |

A simulação ficou restrita à rede local do ambiente de estudos. Nenhum serviço público foi alvo.

## O que o exercício demonstrou

Phishing deste tipo funciona porque a vítima **confia na aparência** da página e envia o formulário sem conferir o endereço real.

No laboratório, após o envio de um login de teste, a ferramenta exibiu no terminal os campos do formulário — inclusive o que interpretou como e-mail e senha. Isso ilustra por que uma página falsa, mesmo sem “quebrar” o site verdadeiro, já é suficiente para obter o que a pessoa digitou.

Pontos observados na evidência:

- O campo de e-mail de teste foi `gabrielraiolr@gmail.com`.
- O campo de senha de teste foi `passwd` (valor propositalmente fraco e fictício).
- Outros parâmetros do formulário também apareceram no log (identificadores de sessão, fuso, dimensões da tela etc.), o que reforça que **tudo o que o formulário envia** pode ser registrado.

## Resultado

Captura do terminal do laboratório, com os campos de teste destacados pela ferramenta:

![Evidência do laboratório: campos de e-mail e senha de teste exibidos no terminal](./images/passwd.png)

A senha `passwd` e o e-mail acima foram usados **somente como dados de demonstração**. Não representam uma conta real comprometida neste exercício.

## Lições de defesa

1. **Confira a URL antes de autenticar.** Página parecida não é página oficial. Prefira digitá-la você mesmo ou usar um favorito confiável.
2. **Exija HTTPS e o domínio correto.** Cadeado sozinho não basta se o endereço for outro.
3. **Desconfie de urgência.** E-mails e mensagens que cobram login imediato são o canal clássico até a página falsa.
4. **Use autenticação em dois fatores.** Mesmo se a senha vazar, o segundo fator reduz o dano.
5. **Gerenciador de senhas.** Ele preenche só o domínio certo; em site clonado o preenchimento automático costuma falhar — isso é um sinal de alerta.
6. **Nunca reutilize senhas reais em laboratório** nem em páginas duvidosas.

## Estrutura do repositório

```text
.
├── README.md
├── images
│   └── passwd.png    # evidência do laboratório
└── .gitignore
```

## Referência de formato

O [repositório exemplo do desafio](https://github.com/cassiano-dio/cibersecurity-desafio-phishing) foi usado apenas como referência de organização da entrega (README + evidência visual).

## Autor

Entrega do desafio de cibersegurança — laboratório de conscientização sobre phishing.
