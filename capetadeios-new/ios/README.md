# 07WIRE no iPhone com Happ

O app iOS abre o painel 07WIRE. Depois do login, o botão **Abrir no Happ** recebe do servidor o perfil VLESS da VPN e o importa no Happ. A conexão VPN é iniciada no Happ.

## Compilar no GitHub

Envie esta pasta e `.github/workflows/ios-happ.yml` para um repositório GitHub. Em **Actions → Build iOS Happ companion → Run workflow**, baixe o artefato `Wire07Happ-unsigned`. Ele contém uma IPA sem assinatura para assinar e instalar com o método que você já usa.

## Publicar o painel

Publique a versão local de `07RemoteVpn.php` no servidor do painel. O app aponta para `https://c4devofcnew.shop/api/07RemoteVpn.php`; sem essa atualização, o botão de importação não aparecerá.

## Alcance atual

O Happ fornece o túnel VLESS no iOS. O painel permite login e edição das configurações salvas. As funções nativas Android que leem ou alteram pacotes do jogo não foram portadas para iOS; a conexão pelo Happ, por si só, não executa essas funções. O perfil VLESS só é entregue após uma sessão autenticada no painel.
