# TODO — CLIPADOR SILVA MOBILE

## Dashboard gamer e identidade visual
- [ ] Entregar interface vertical premium com preto predominante, vermelho principal `#FF3038`, detalhes azuis `#168CFF`, cards arredondados, animações fluidas, ícones profissionais e navegação inferior.
- [ ] Exibir logo CLIPADOR SILVA, perfil do usuário, jogos favoritos, últimos clipes, clipes populares, botão de gravação, acesso à biblioteca, feed da comunidade e notificações.

## Captura e gravação Android
- [ ] Integrar gravação real com MediaProjection API, indicador de gravação, iniciar/finalizar, pausa/continuação, salvamento automático e recuperação quando possível.
- [ ] Integrar foreground service e áudio interno quando permitido pelo Android/jogo, microfone, fontes selecionáveis e modos sem microfone/sem áudio.
- [ ] Implementar clipes instantâneos de 15, 30, 45, 60, 90 e 120 segundos com buffer circular quando tecnicamente possível; se não for possível, explicar a limitação e oferecer gravação contínua.
- [ ] Implementar botão flutuante sobre jogos mediante autorização, com salvar último clipe, iniciar/pausar/parar, posição, tamanho, transparência, ocultação e cor configuráveis.

## Biblioteca, player e edição
- [ ] Criar galeria com todos, recentes, favoritos, por jogo, por data, pesquisa e filtros; exibir miniatura, nome, duração, data, resolução, FPS e tamanho.
- [ ] Disponibilizar reproduzir, renomear, excluir, favoritar, compartilhar, exportar e abrir na galeria do Android.
- [ ] Criar player com play/pause, progresso, avanço/retrocesso, volume, tela cheia, velocidade e informações.
- [ ] Criar editor com corte, divisão, remoção de trechos, ajuste de início/fim, velocidade, texto, recorte, proporções 16:9/9:16/1:1 e presets TikTok/Shorts/Reels/Discord.

## Dados, contas e comunidade
- [ ] Persistir jogos, clipes, metadados, favoritos, publicações, curtidas, comentários, seguidores, denúncias e preferências com banco real e ownership por usuário.
- [ ] Usar Manus OAuth para cadastro/login e suportar foto, nome, biografia, perfil público/privado, histórico, clipes publicados e favoritos.
- [ ] Criar feed público com publicação, busca, categorias por jogo, curtidas, comentários, compartilhamento, seguir e denúncias.

## Jogos, highlights e configurações
- [ ] Biblioteca de jogos incluindo Free Fire, Free Fire MAX, PUBG Mobile, COD Mobile, Roblox, Minecraft e outros instalados/adicionados manualmente com perfis individuais.
- [ ] Implementar highlights por marcação manual e integrações oficiais/eventos compatíveis, sem alegar detecção fictícia de kills ou acesso a dados protegidos.
- [ ] Expor resolução 480p/720p/1080p/nativa quando suportada, FPS 24/30/60/90 quando suportado, bitrate, codec, orientação, áudio, armazenamento, notificações, tema, idioma e economia de bateria sem opções incompatíveis.

## Desempenho e entrega
- [ ] Otimizar RAM/CPU, usar codificação por hardware quando disponível, monitorar temperatura/armazenamento, tratar interrupções e compatibilidade de fabricantes.
- [ ] Rodar diagnósticos, banco, lint/testes e preparar checkpoint; declarar claramente o que depende de APK/build Android e não é validado pela prévia web.
