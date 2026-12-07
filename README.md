# Gaara: Little Shiba Life (protótipo 0.1)

## O que já funciona
- Interface mobile em pixel-art-inspired style
- Alimentar, brincar, carinho e soneca
- Indicadores de fome, energia, higiene e felicidade
- Diário de interações e travessuras
- Salvamento local no navegador (localStorage)
- Manifest e service worker para instalação como PWA

## Como testar
Abra `index.html` no navegador para testar a interface. O salvamento funciona no mesmo navegador/dispositivo.

## Como instalar como aplicativo no Android
Para instalar como PWA, publique estes arquivos em um endereço HTTPS (por exemplo, GitHub Pages ou outro serviço de hospedagem estática). Depois:
1. Abra o endereço no Chrome do Android.
2. Abra o menu ⋮.
3. Escolha "Instalar app" ou "Adicionar à tela inicial".

A instalação PWA exige HTTPS ou localhost. Abrir o HTML localmente não ativa a instalação PWA.

## Limitações desta versão
- É um protótipo inicial; o cão é uma ilustração SVG em blocos, não uma animação sprite completa.
- O tempo simulado é simples e não é um relógio contínuo confiável.
- A primeira versão não tem notificações, conta, sincronização nem conversação com IA.
- O service worker usa cache básico; para atualizações futuras, a versão do cache deverá ser incrementada.
