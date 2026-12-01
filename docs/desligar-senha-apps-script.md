# Desligar a senha no Apps Script

A página agora abre a calculadora sem pedir senha. Se o navegador ainda tiver a chave gravada (`lumiChave`), ela continua sendo enviada no campo `chave` do POST — o contrato da API não muda. Assim a dash segue funcionando **antes** de você alterar o script.

Hoje o `doPost` em `Código.gs` faz isto (por volta da leitura da propriedade `CHAVE`):

```javascript
var chave = PropertiesService.getScriptProperties().getProperty('CHAVE');
if (!chave || body.chave !== chave) {
  Utilities.sleep(800); // atrasa tentativas de adivinhar a senha
  return json_({ ok: false, erro: 'Chave inválida' });
}
```

Atenção: se a propriedade `CHAVE` estiver vazia ou não existir, esse `if (!chave || ...)` **ainda recusa** todos os pedidos. Apagar a propriedade sem mudar o código quebra a API.

## Caminho recomendado (sem senha)

1. Abra a planilha **Lumi Custos - Base de Peças**.
2. Menu **Extensões > Apps Script**.
3. No arquivo `Código.gs` (ou `Code.gs`), troque só a condição acima por:

```javascript
var chave = PropertiesService.getScriptProperties().getProperty('CHAVE');
if (chave && body.chave !== chave) {
  Utilities.sleep(800); // atrasa tentativas de adivinhar a senha
  return json_({ ok: false, erro: 'Chave inválida' });
}
```

Com isso: se `CHAVE` ainda existir, a API exige a senha (a página envia a que estiver salva no navegador); se `CHAVE` estiver vazia ou for apagada, a API aceita os pedidos sem senha.
4. Clique em **Salvar** (ícone de disquete). Não publique uma implantação nova ainda se quiser só conferir o texto.
5. **Implantar > Gerenciar implantações** > ícone de lápis na implantação da **App da Web** que a dash já usa > **Versão: Nova versão** > **Implantar**. A URL (`/exec`) precisa continuar a mesma.
6. Para tirar a senha de vez: engrenagem **Configurações do projeto** > **Propriedades do script** > apague a propriedade `CHAVE` (ou deixe o valor em branco) > **Salvar**.
7. Recarregue a dash com Cmd+Shift+R. Opcional: no navegador, apague `lumiChave` no armazenamento local.

## Mitigação mais leve (leitura aberta, escrita com senha)

Se preferir não deixar a planilha totalmente aberta, em vez do `if` acima use:

```javascript
var chave = PropertiesService.getScriptProperties().getProperty('CHAVE');
var acao = body.acao || 'salvar';
var escrita = acao === 'salvar' || acao === 'salvar_parametros' || acao === 'atualizar_markup';
if (chave && escrita && body.chave !== chave) {
  Utilities.sleep(800);
  return json_({ ok: false, erro: 'Chave inválida' });
}
```

`login`, `listar` e `ler_parametros` ficam sem senha; salvar peça, parâmetros ou markup ainda exige a `CHAVE`. Depois siga os passos 4 e 5 (e **não** apague a `CHAVE`). A página só pede a senha se uma escrita for recusada, ou se a API antiga ainda rejeitar a leitura.

## Risco

A URL da API está no `index.html` público do GitHub Pages. Sem senha (ou com a leitura aberta), quem achar essa URL pode ler a planilha; se a escrita também estiver aberta, pode alterar peças e parâmetros. Não compartilhe a URL do `/exec` e, se quiser voltar atrás, recrie a propriedade `CHAVE` e reverta a condição para a versão antiga (com `if (!chave || body.chave !== chave)`), depois publique uma **Nova versão**.
