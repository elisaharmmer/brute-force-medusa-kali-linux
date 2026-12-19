# Força bruta de senhas com Medusa e Kali Linux — um estudo prático

Este repositório é o meu registro de estudo sobre **ataques de força bruta** dentro do Bootcamp de Cibersegurança da Santander na DIO. A proposta do desafio era entender como esse tipo de ataque funciona na prática usando o **Kali Linux** e a ferramenta **Medusa** contra ambientes propositalmente vulneráveis, como o **Metasploitable 2** e o **DVWA**.

## Por onde comecei: o que é força bruta

Força bruta, no fundo, é insistência automatizada. Em vez de "adivinhar" uma senha, a ferramenta testa centenas ou milhares de combinações de usuário e senha até uma dar certo. O que mudou a minha cabeça enquanto estudava foi perceber que "força bruta" não é uma coisa só — existem variações, e cada uma tem uma lógica própria:

- **Força bruta pura:** testa todas as combinações possíveis de caracteres. Só é viável contra senhas curtas, porque o número de tentativas explode conforme o tamanho aumenta.
- **Ataque de dicionário:** em vez de tentar tudo, usa uma lista pronta de senhas prováveis (as famosas *wordlists*). É muito mais rápido e, infelizmente, muito eficaz, porque as pessoas repetem as mesmas senhas fracas.
- **Password spraying:** inverte a lógica. Testa **uma** senha comum contra **vários** usuários. A sacada aqui é não disparar o bloqueio por tentativas: como cada usuário recebe só uma ou duas tentativas, o ataque passa despercebido de mecanismos que bloqueiam "muitas falhas no mesmo login".
- **Credential stuffing:** reaproveita pares de usuário e senha que vazaram em outros serviços, apostando que a pessoa reutiliza a mesma senha em tudo.

Essa distinção entre força bruta tradicional e password spraying foi, pra mim, um dos aprendizados mais valiosos do módulo, porque muda completamente como você detecta o ataque do lado defensivo.

## As ferramentas que apareceram no caminho

O curso não ficou só no Medusa. Ao longo das aulas passei por um panorama de ferramentas de quebra de autenticação, e achei importante entender onde cada uma se encaixa, porque não existe "a melhor" — existe a certa para cada situação:

- **Medusa** — brute-forcer de login modular e paralelo. Foi a ferramenta principal do desafio. Trabalha por módulos (FTP, SMB, HTTP, SSH...) e é rápida porque testa várias conexões ao mesmo tempo.
- **Hydra** — bem parecida com o Medusa em propósito, mas, pelo que estudei, se sai melhor em **formulários web** que dependem de cookie e sessão.
- **Ncrack** — focada em serviços de rede, com boa integração ao Nmap.
- **John the Ripper** — aqui a lógica é diferente: trabalha **offline**, quebrando hashes de senha já obtidos, e não testando login após login num serviço vivo.
- **WPScan** — especializada em WordPress.
- **Patator** — multiuso e bastante flexível para automação.

Entender que John é offline (quebra de hash) e que Medusa/Hydra são online (tentativas contra um serviço) foi um divisor de águas pra mim. São problemas diferentes.

## O ambiente de laboratório

O cenário clássico do desafio é montar duas máquinas virtuais no VirtualBox, conectadas numa **rede interna / host-only**, sem acesso à internet — justamente para o laboratório ficar fechado em si mesmo:

- **Kali Linux** como a máquina atacante, que já vem com Medusa, Hydra, Nmap e as wordlists.
- **Metasploitable 2** como alvo vulnerável, com vários serviços expostos de propósito (FTP, SMB, serviços web). A credencial padrão dele é `msfadmin:msfadmin`, o que já diz muito sobre por que senhas padrão são perigosas.
- O **DVWA** (Damn Vulnerable Web Application) entra como o alvo web, para a parte de formulário de login.

O primeiro passo, antes de qualquer ataque, é reconhecimento. Com o Nmap a partir do Kali dá pra mapear o que está aberto no alvo:

```bash
nmap -sV -p- 192.168.56.101
```

Esse comando lista portas e versões dos serviços. É daqui que sai a decisão de qual serviço atacar — porta 21 (FTP), 139/445 (SMB), 80 (HTTP). Reconhecimento primeiro, ataque depois: essa ordem ficou clara.

## As wordlists

Nenhum ataque de dicionário existe sem uma boa lista. Para estudo, uma lista pequena já ilustra a ideia:

**`usuarios.txt`**
```
root
admin
msfadmin
user
service
```

**`senhas.txt`**
```
123456
password
admin
msfadmin
senha123
qwerty
```

No mundo real, usa-se listas enormes como a `rockyou.txt`, que já vem no Kali (`/usr/share/wordlists/rockyou.txt`) e reúne milhões de senhas que já vazaram por aí. Também é possível gerar listas sob medida com o `crunch`, quando se tem alguma pista sobre o padrão de senha do alvo. O que isso me ensinou, na real, é o outro lado: se a minha senha está numa dessas listas, ela já era.

## Cenário 1 — Força bruta em FTP

Esse é o caso mais direto para entender a sintaxe do Medusa. A estrutura geral é:

```
medusa [-h host | -H arquivo] [-u usuario | -U arquivo] [-p senha | -P arquivo] -M modulo [opções]
```

Testando uma lista de senhas contra um usuário conhecido no FTP:

```bash
medusa -h 192.168.56.101 -u msfadmin -P senhas.txt -M ftp
```

E testando lista de usuários **e** de senhas ao mesmo tempo:

```bash
medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp -t 4 -f
```

As opções que precisei entender:

| Opção | O que faz |
|---|---|
| `-u` / `-U` | Usuário único / arquivo de usuários |
| `-p` / `-P` | Senha única / arquivo de senhas |
| `-M` | Módulo (o serviço alvo) |
| `-t` | Quantos logins testar em paralelo |
| `-f` | Para no primeiro acesso válido encontrado |
| `-e ns` | Testa também senha vazia e senha igual ao nome do usuário |

Quando uma credencial é encontrada, o Medusa marca a linha com `ACCOUNT FOUND` e `[SUCCESS]`. Como o Metasploitable usa `msfadmin:msfadmin`, esse cenário cai rápido — e é exatamente esse o ponto didático: credencial padrão não resiste a nada.

## Cenário 2 — Força bruta em formulário web (DVWA)

Aqui bateu uma das lições mais interessantes do desafio. O módulo `http` do Medusa não lida bem com formulários web que dependem de cookie de sessão e token, então, na prática, a ferramenta mais adequada pro formulário da DVWA é o **Hydra**.

O caminho que estudei para esse cenário:

1. Logar na DVWA e deixar o nível de segurança em **Low**;
2. Capturar o `PHPSESSID` e o cookie de segurança (pelo DevTools do navegador ou pelo Burp Suite);
3. Descobrir a mensagem de erro de login inválido — na DVWA é `Username and/or password incorrect.`.

Com isso, o Hydra monta o ataque contra o formulário:

```bash
hydra -l admin -P senhas.txt 192.168.56.102 http-get-form \
"/dvwa/vulnerabilities/brute/:username=^USER^&password=^PASS^&Login=Login:Username and/or password incorrect.:H=Cookie: PHPSESSID=SEU_ID; security=low"
```

Quebrando a parte do formulário: `^USER^` e `^PASS^` são onde o Hydra injeta cada tentativa, e a mensagem de erro serve de referência — enquanto ela aparecer, o login falhou; quando parar de aparecer, achou. Entender essa mecânica de "condição de falha" foi o que fez o comando deixar de ser decoreba e virar lógica.

## Cenário 3 — Password spraying em SMB

Esse cenário simula uma empresa mal configurada e é onde o password spraying brilha. Em vez de martelar um usuário com mil senhas (o que levantaria alertas), testo **uma senha comum em muitos usuários de uma vez**.

Primeiro, enumero os usuários do SMB:

```bash
enum4linux -U 192.168.56.101
```

ou, pelo Nmap:

```bash
nmap --script smb-enum-users -p 139,445 192.168.56.101
```

Com a lista de usuários em mãos, o spraying com o módulo `smbnt` do Medusa fica assim:

```bash
medusa -h 192.168.56.101 -U usuarios.txt -p "msfadmin" -M smbnt
```

Repara que agora é `-p` (senha única), não `-P`. Essa diferença de uma letra muda toda a estratégia do ataque. Foi esse detalhe que me fez entender, de verdade, por que spraying escapa dos bloqueios por tentativa.

## Validando o acesso

Achar a credencial é só metade. O passo seguinte é confirmar que ela realmente dá acesso, com o próprio serviço:

```bash
# FTP
ftp 192.168.56.101

# SMB — lista e acessa compartilhamentos
smbclient -L //192.168.56.101/ -U msfadmin
smbclient //192.168.56.101/tmp -U msfadmin
```

## As limitações do Medusa

Uma das aulas finais tratava justamente das limitações da ferramenta, e achei honesto o curso trazer isso. O que tirei:

- O módulo web é fraco para formulários com sessão e token — por isso o Hydra se sai melhor na DVWA.
- Contra defesas como bloqueio de conta, rate limiting e CAPTCHA, o ataque perde força ou simplesmente para. Ou seja: as defesas funcionam.
- A velocidade do Medusa gera **muito ruído**. Um monte de tentativas de login em segundos é algo que qualquer monitoramento minimamente decente consegue enxergar.

Esse último ponto conversa diretamente com o que me interessa na área: do lado de quem defende, esse ruído é um presente, porque é o que dispara o alerta.

## O que realmente importa: como se defende

Essa é a parte que eu quis desenvolver mais, porque estudar o ataque só vale se virar defesa. As contramedidas contra força bruta que consolidei:

- **MFA / autenticação em dois fatores** — pra mim, a defesa mais forte. Mesmo que o atacante acerte a senha, ele esbarra no segundo fator. Resolve a raiz do problema.
- **Política de senhas** — exigir senhas longas, únicas e fora das listas de vazamento. Senha fraca é o que torna o dicionário viável.
- **Bloqueio de conta e `fail2ban`** — travar a conta ou banir o IP após X tentativas falhas.
- **Rate limiting** — limitar tentativas por tempo/por IP, com atrasos progressivos, tira a velocidade que a força bruta precisa.
- **No lado web** — CAPTCHA, token anti-CSRF e mensagens de erro que não revelam se o usuário existe.
- **Higiene de contas** — remover usuários padrão e anônimos, desabilitar serviços que ninguém usa. O `msfadmin:msfadmin` do laboratório é o exemplo perfeito do que *não* fazer.
- **Monitoramento** — e aqui está, pra mim, o coração da coisa: um bom monitoramento detecta tanto a força bruta clássica (muitas falhas num mesmo usuário) quanto o password spraying (uma senha batendo em vários usuários a partir da mesma origem). São assinaturas diferentes, e saber distinguir as duas é o que separa um alerta útil de um ruído ignorado.

## Reflexão final

O que me ficou desse desafio não foi "aprendi a quebrar um FTP". Foi entender que força bruta é, antes de tudo, uma aposta na preguiça: senha padrão, senha reutilizada, serviço esquecido ligado, ausência de segundo fator. Cada comando que estudei aqui só funciona porque, do outro lado, alguém deixou uma dessas portas abertas.

A parte que mais me prendeu foi a ponte entre ataque e detecção. Ver o ataque de perto — a velocidade do Medusa, o barulho que ele faz, a lógica silenciosa do spraying — me deu uma noção muito mais concreta de *o que procurar* num ambiente monitorado. Não dá pra detectar bem aquilo que você nunca viu funcionar. Esse foi o maior ganho: sair do "a força bruta é perigosa" genérico e entender, na prática, o formato exato que ela tem quando aparece.

Levo daqui, principalmente, o reflexo de olhar para qualquer autenticação e perguntar: tem segundo fator? Tem bloqueio? Alguém está olhando os logs? Se a resposta for não, a força bruta não é uma ameaça teórica — é só uma questão de tempo.

---

## Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa no Kali](https://www.kali.org/tools/medusa/)
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Nmap](https://nmap.org/book/man.html)
- [Hydra (THC-Hydra)](https://github.com/vanhauser-thc/thc-hydra)

---

*Estudo desenvolvido durante o Bootcamp de Cibersegurança da Santander na DIO*
