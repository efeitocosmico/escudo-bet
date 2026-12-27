# Escudo Anti-Bet

## Gerar o APK pelo GitHub (no computador)
1. Crie uma conta em github.com e um repositório novo.
2. Extraia o zip e envie **o conteúdo** da pasta `escudo` (Add file > Upload files).
3. Confira se `.github/workflows/apk.yml` foi junto. Se não, crie com Add file > Create new file, usando esse caminho.
4. Abra a aba **Actions**, espere "Gerar APK" terminar e baixe `escudo-anti-bet`.

Se o processo falhar, copie a mensagem de erro e envie ao Claude.

## Alternativa: Android Studio
Abra a pasta `escudo` e use Build > Build APK.

## No celular
1. Instale o APK. O Android vai pedir confirmações extras para apps de fora da loja.
2. Se a Acessibilidade aparecer como "configuração restrita": Ajustes > Apps > Escudo Anti-Bet > menu de três pontos > Permitir configurações restritas.
3. Abra o app, ligue o bloqueio e **teste antes** de ativar a trava.

## Limites desta versão
- Não reconhece imagens: bloqueia por endereço, nome do app, nome do jogo e texto digitado.
- A trava pode ser contornada pelo modo de segurança ou mudando o relógio.
- Pode bloquear notícias ou conversas que citem apostas.
