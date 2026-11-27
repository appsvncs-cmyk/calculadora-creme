# Lançamento da Calculadora de Creme

## O que será publicado

A calculadora atual é um site leve, feito em um único arquivo chamado `index.html`. Ele pode ser hospedado gratuitamente no GitHub Pages e aberto pelo navegador do celular.

**Importante:** o resultado inicial de 61,47 L foi ajustado para reproduzir a planilha de referência. Antes de usar a calculadora numa operação real, o responsável pelo processo deve validar a fórmula e as constantes.

## Etapa 1 — Validar a calculadora

Antes de publicar:

1. Confira se os valores iniciais correspondem à planilha:
   - Produção: 5.400 L
   - Gordura do balão: 3,41%
   - Gordura desejada: 2,80%
   - Gordura do creme: 57,0%
   - Peso de 1 L de creme: 852 g
2. Confirme que, com esses valores, o resultado exibido é **61,47 L**.
3. Teste valores diferentes e veja se o resultado muda.
4. Teste valores inválidos, como produção igual a zero ou gordura desejada maior que a gordura inicial. A calculadora deve pedir a correção dos dados.
5. Peça a alguém responsável pelo processo para confirmar que a estimativa é adequada ao uso pretendido.

**Não libere para uso operacional** enquanto a fórmula não tiver sido aprovada.

## Etapa 2 — Preparar o arquivo

1. Use o HTML da calculadora criado nesta conversa.
2. Salve o conteúdo em um arquivo chamado `index.html`.
3. Confira se o nome está exatamente assim, em letras minúsculas.
4. Abra o arquivo no navegador do computador e teste a calculadora.

O `index.html` deve ficar na raiz do repositório — não dentro de outra pasta.

## Etapa 3 — Criar um repositório no GitHub

1. Entre em [github.com](https://github.com/) ou crie uma conta.
2. Escolha **New repository** para criar um repositório.
3. Dê um nome simples, por exemplo `calculadora-creme`.
4. Selecione **Public** para que o site possa ser hospedado gratuitamente pelo GitHub Pages.
5. Se quiser, marque a opção para criar um README.
6. Confirme em **Create repository**.

Não coloque senhas, dados de clientes ou informações confidenciais no repositório. A calculadora atual funciona sem servidor e não precisa de credenciais.

## Etapa 4 — Enviar o arquivo

1. Na página do repositório, escolha a opção para adicionar ou enviar arquivos.
2. Envie `index.html` para a raiz do repositório.
3. Confirme que o arquivo aparece na lista principal.
4. Salve as alterações usando **Commit changes**.

Se criou o repositório com um README, ele pode ficar junto do `index.html`; isso não impede a publicação.

## Etapa 5 — Ativar o GitHub Pages

1. No repositório, abra **Settings**.
2. No menu lateral, abra **Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch principal, geralmente `main`.
5. Selecione a pasta `/(root)`.
6. Salve a configuração.
7. Aguarde a publicação. O GitHub mostrará o endereço do site nessa mesma área.

O endereço costuma seguir este formato: `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Etapa 6 — Testar a versão publicada

Abra o endereço do site e confirme:

- A página carrega sem erros.
- Os campos podem ser editados.
- O botão **Calcular retirada** atualiza o resultado.
- Os valores inválidos são tratados corretamente.
- A página funciona em uma tela pequena.
- O resultado inicial corresponde ao valor de referência validado.

Faça os testes tanto no computador quanto no próprio celular. Às vezes, a publicação leva alguns minutos para ficar disponível.

## Etapa 7 — Abrir no Android

1. Abra o endereço publicado no Chrome do celular.
2. Faça os testes da etapa anterior.
3. No menu do navegador, escolha **Adicionar à tela inicial** ou uma opção equivalente.
4. Confirme a criação do atalho.
5. Abra a calculadora pelo novo ícone e teste novamente.

Isso cria um acesso rápido pela tela inicial. **Não instala um APK nem publica o app na Play Store.** A página pode continuar exibindo elementos do navegador. Para uma experiência instalável mais integrada, o projeto precisaria de arquivos adicionais de PWA, como um manifesto e ícones apropriados.

## Etapa 8 — Atualizar a calculadora depois do lançamento

Quando precisar corrigir ou melhorar o projeto:

1. Edite o `index.html`.
2. Envie a versão atualizada ao mesmo repositório, substituindo o arquivo anterior.
3. Registre uma descrição clara da alteração no commit.
4. Aguarde a nova publicação.
5. Abra o endereço novamente e teste a mudança.

Se o celular continuar mostrando uma versão antiga, atualize a página ou feche e reabra o navegador.

## Etapa 9 — Cuidados para a operação

- Informe que o resultado é uma estimativa até a fórmula ser validada.
- Defina quem pode alterar a fórmula e os valores padrão.
- Registre a versão aprovada e a data da validação.
- Teste a calculadora sempre que modificar fórmulas ou campos.
- Mantenha uma cópia local do arquivo aprovado.
- Se encontrar um erro, corrija ou desative o acesso até a versão corrigida estar publicada.

## Checklist final

- [ ] Fórmula e constantes conferidas pelo responsável técnico.
- [ ] Resultado de referência validado.
- [ ] `index.html` testado localmente.
- [ ] Repositório criado no GitHub.
- [ ] `index.html` enviado para a raiz do repositório.
- [ ] GitHub Pages ativado para a branch principal e a pasta raiz.
- [ ] Endereço público testado no computador.
- [ ] Endereço testado no Android.
- [ ] Atalho adicionado à tela inicial, se desejado.
- [ ] Responsável por atualizações e validações definido.

## Custos e limites

O GitHub Pages pode hospedar gratuitamente este site estático. O atalho na tela inicial também não exige publicar o projeto na Play Store. Um APK nativo ou uma publicação na loja são caminhos diferentes e podem exigir ferramentas, cadastro ou custos próprios.