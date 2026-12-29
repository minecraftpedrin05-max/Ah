# 🖥️ RDP Windows na Nuvem via GitHub Actions + Tailscale + Backup Automático

**Pacote Digital — Script + Tutorial de Instalação**

Automação pronta que cria uma máquina **Windows temporária na nuvem** usando **GitHub Actions**, libera acesso por **Área de Trabalho Remota (RDP)** através de uma rede privada segura (**Tailscale**) e mantém seus arquivos salvos automaticamente em um branch do próprio GitHub para não perder nada quando a sessão terminar.

> ⚠️ **Proteção do código:** este documento descreve o funcionamento e o passo a passo de instalação. O arquivo do script (`.yml`) é entregue separadamente ao comprador e **não está exposto neste README**.

---

## 📦 O que vem no pacote

Ao adquirir o pacote, você recebe:

1. **Arquivo do Workflow (`rdp.yml`)** — script completo já configurado com:
   - criação automática de usuário RDP com senha aleatória forte;
   - instalação automática do Tailscale;
   - instalação automática do Roblox Studio;
   - sistema de backup e restauração automática;
   - desligamento em duas fases para salvar tudo antes do limite do GitHub.
2. **Este README / Tutorial** — guia completo do zero até a conexão pelo celular ou PC.
3. **Suporte básico de instalação** — orientação em caso de dúvidas na configuração inicial.

---

## ✨ Recursos do sistema

- ✅ **Máquina Windows real na nuvem** rodando em runner oficial do GitHub (`windows-latest`).
- ✅ **Acesso remoto via RD Client** (Windows, Android, iOS ou macOS).
- ✅ **Segurança por VPN privada (Tailscale)** — não é necessário abrir IP público nem mexer em roteador.
- ✅ **Usuário e senha gerados aleatoriamente** a cada inicialização (mais seguro que senha fixa).
- ✅ **Instalação automática do Roblox Studio** ao ligar o ambiente.
- ✅ **Backup automático a cada 3 minutos** em branch separado do repositório.
- ✅ **Restauração automática** dos arquivos ao iniciar uma nova sessão.
- ✅ **Desligamento inteligente em 2 fases**:
  - Fase 1 (≈ 5h45): o RDP é encerrado e a máquina "cai" para o usuário;
  - Fase 2 (≈ 5h45–6h00): o processo continua escondido apenas para finalizar o backup e enviar ao GitHub antes de desligar de verdade.
- ✅ **Gatilho de salvamento manual opcional** dentro do Windows.

---

## 🧠 Como funciona (visão geral)

1. Você dispara o workflow manualmente no GitHub.
2. O GitHub sobe uma máquina Windows limpa.
3. O script configura o RDP, cria o usuário, instala Tailscale e Roblox Studio.
4. O script baixa o backup salvo no branch `estado-pc` (se já existir) e restaura seus arquivos.
5. O log do GitHub exibe o **IP do Tailscale**, **usuário** e **senha** da sessão.
6. Você conecta pelo aplicativo Tailscale + RD Client.
7. Enquanto estiver ligado, o backup roda sozinho a cada 3 minutos.
8. Perto do fim do limite, o RDP é encerrado e o backup final é enviado antes de a máquina ser desligada pelo GitHub.

---

## 📋 Requisitos do comprador

Para usar o sistema, você precisa ter:

- Uma **conta no GitHub**;
- Uma **conta no Tailscale** e uma **Auth Key** gerada por você (gratuito no plano pessoal);
- O aplicativo **Tailscale** instalado no aparelho onde vai acessar (celular ou computador);
- O aplicativo **RD Client** (Microsoft Remote Desktop) no aparelho de acesso;
- Opcional: arquivos/projetos já salvos em backup (ex.: mapas do Roblox Studio).

---

## 🚀 Tutorial de Instalação (Passo a Passo)

### Passo 1 — Criar o repositório no GitHub
1. Acesse sua conta no GitHub.
2. Crie um repositório novo.
3. Recomendação importante: marque como **Private (Privado)**.  
   *Motivo: os logs do GitHub exibem informações da sessão (IP e senha gerada). Em repositório privado, somente você vê.*

### Passo 2 — Enviar o script para o repositório
1. Dentro do repositório, crie a pasta:
   `.github/workflows/`
2. Faça o upload do arquivo `rdp.yml` recebido no pacote para dentro dessa pasta.

### Passo 3 — Criar sua chave no Tailscale
1. Entre no painel do Tailscale.
2. Vá em **Settings → Keys**.
3. Clique em **Generate auth key**.
4. Copie a chave gerada (começa com `tskey-auth-...`).  
   *Guarde bem: ela será usada apenas na configuração do GitHub.*

### Passo 4 — Configurar o Secret no GitHub
1. No repositório, vá em **Settings → Secrets and variables → Actions**.
2. Clique em **New repository secret**.
3. Nome do secret:
   `TAILSCALE_AUTH_KEY`
4. Valor: cole a sua chave do Tailscale gerada no passo anterior.
5. Salve.

### Passo 5 — Liberar permissão de escrita do Actions
1. Ainda no repositório, vá em **Settings → Actions → General**.
2. Procure a seção **Workflow permissions**.
3. Selecione **Read and write permissions**.
4. Salve.

*Essa etapa é necessária para que o backup automático consiga gravar os arquivos no branch `estado-pc`.*

### Passo 6 — Iniciar a máquina
1. Vá na aba **Actions** do repositório.
2. Clique no workflow **RDP**.
3. Clique em **Run workflow** e confirme.
4. Aguarde a execução dos passos (leva alguns minutos na primeira vez).

### Passo 7 — Copiar os dados de acesso
1. Quando chegar no passo de manter conexão ativa, abra o log dessa etapa.
2. Você verá um bloco parecido com:
   - **Address:** IP privado Tailscale (`100.x.x.x`);
   - **Username:** `RDP` (ou `.\RDP`);
   - **Password:** senha aleatória gerada na sessão.
3. Copie esses três dados.

### Passo 8 — Conectar pelo celular ou PC
1. No celular/PC, abra o **Tailscale** e faça login na mesma conta da chave usada.
2. Abra o **RD Client** (ou Conexão de Área de Trabalho Remota no Windows).
3. Adicione um PC com:
   - IP: o **Address** copiado;
   - Usuário: `RDP` ou `.\RDP`;
   - Senha: a **Password** copiada.
4. Conecte. A área de trabalho do Windows vai abrir.

---

## 💾 Como funciona o Backup Persistente

O Windows do GitHub Actions é **temporário**: ao encerrar a sessão, o disco da máquina é apagado.  
Para evitar perda, o sistema usa um **branch separado no próprio repositório chamado `estado-pc`**.

### O que é salvo automaticamente a cada 3 minutos:
- Pasta `C:\Dados` (recomendada para salvar seus projetos e arquivos);
- Pasta de projetos do Roblox (`Documents\Roblox`);
- Pasta local de configurações/plugins do Roblox (`AppData\Local\Roblox`);
- Arquivo de estado/configurações (`database/pc_state.json`).

### O que acontece quando você liga de novo:
1. O script verifica se o branch `estado-pc` existe;
2. Baixa o backup mais recente;
3. Restaura tudo dentro de `C:\Dados` e no perfil do usuário `RDP`;
4. Reinstala o Roblox Studio;
5. Você continua de onde parou.

### ⚠️ Limitações do backup
- Arquivos individuais com mais de **100 MB** não sobem pelo Git comum;
- Programas instalados fora de `C:\Dados` **não são preservados** (exceção: Roblox Studio, que é reinstalado automaticamente);
- Recomendação: salve sempre seus projetos em `C:\Dados` ou nas pastas monitoradas do Roblox.

---

## ⏱️ Tempo de Sessão e Desligamento

O GitHub Actions possui limite máximo de **6 horas (360 minutos)** por execução.  
O sistema foi ajustado para aproveitar esse tempo da forma mais segura possível:

| Momento | O que acontece |
|---|---|
| Início | Máquina sobe, configura tudo e libera acesso |
| A cada 3 min | Backup automático é enviado ao GitHub |
| ≈ 5h45 | O usuário RDP é desconectado e o serviço de RDP é encerrado |
| ≈ 5h45–6h00 | O processo continua oculto apenas para concluir o backup final |
| ≈ 6h00 | O GitHub encerra a máquina temporária |

*Você não precisa desligar manualmente: o sistema faz o encerramento seguro sozinho.*

### Salvamento manual (opcional)
Se quiser forçar um backup antes de sair, basta criar um arquivo chamado `salvar_agora.txt` na raiz do disco `C:\` dentro do Windows remoto.  
O sistema detecta o arquivo em poucos segundos, realiza o backup e remove o gatilho automaticamente.

---

## ⚠️ Avisos Importantes e Limitações

Leia com atenção antes de usar:

- **Não é um VPS 24 horas.** É uma máquina temporária com limite de até 6 horas por sessão (regra do GitHub Actions).
- **Cada pessoa deve usar a própria conta GitHub e a própria chave Tailscale.**
- **Cota gratuita do GitHub:** repositórios privados consomem minutos da cota mensal gratuita; runners Windows consomem em dobro. Sessões longas podem esgotar a cota rapidamente.
- **Repositório público:** não consome cota, mas os logs ficam visíveis publicamente (incluindo IP e senha da sessão). Use com consciência.
- **Sessão única:** o Windows só permite um usuário `RDP` logado por vez. Se duas pessoas entrarem ao mesmo tempo com o mesmo usuário, uma derruba a outra.
- **Contas externas:** dados de contas em serviços (Roblox, e-mail, etc.) não ficam salvos no PC; eles pertencem aos serviços. O backup cobre apenas os arquivos locais da máquina.
- **Uso responsável:** o pacote é fornecido para fins educacionais, testes pessoais e automação. O comprador é responsável por respeitar os Termos de Uso do GitHub, do Tailscale e de qualquer software instalado.
- **Não compartilhe sua `TAILSCALE_AUTH_KEY` nem deixe o repositório público com logs sensíveis.**

---

## 🧩 Solução de Problemas

| Problema | Causa provável | Solução |
|---|---|---|
| Não conecta no RDP | Tailscale desconectado no aparelho | Abrir o app Tailscale e confirmar login na mesma rede |
| Diz que usuário/senha está incorreto | Domínio preenchido errado | Usar `RDP` ou `.\RDP` |
| Backup não aparece no GitHub | Permissão de escrita bloqueada | Ativar *Read and write permissions* em Settings → Actions |
| A máquina desligou antes do esperado | Cota do GitHub esgotada ou falha em etapa | Conferir consumo de minutos e logs do Actions |
| Perdeu arquivos ao religar | Arquivo salvo fora das pastas monitoradas | Salvar sempre em `C:\Dados` ou nas pastas do Roblox |
| Roblox Studio não abriu | Instalação inicial ainda em andamento | Aguardar alguns minutos ou reiniciar a sessão |
| Tailscale não atribui IP | Chave inválida/expirada | Gerar nova Auth Key no Tailscale e atualizar o Secret |

---

## ❓ Perguntas Frequentes (FAQ)

**1. Posso usar no celular?**  
Sim. Basta instalar o Tailscale e o RD Client no celular.

**2. Precisa de PC ligado 24h?**  
Não. A máquina roda na nuvem do GitHub; você só precisa acessar de algum aparelho.

**3. Os arquivos ficam salvos para sempre?**  
Ficam salvos no branch `estado-pc` do seu repositório enquanto você mantiver o repositório. Se apagar o repositório/branch, perde o backup.

**4. Posso emprestar para um amigo usar ao mesmo tempo?**  
Não é recomendado com o mesmo usuário `RDP` (um derruba o outro). Para uso simultâneo, o ideal é cada um usar o próprio repositório.

**5. O Roblox Studio já vem instalado?**  
Sim, o script instala automaticamente ao iniciar a máquina.

**6. Funciona com qualquer versão do Windows?**  
A máquina sobe com o Windows Server mais recente disponível no runner `windows-latest` do GitHub Actions.

---

## 📄 Licença e Uso

Pacote digital fornecido no estado em que se encontra, para fins de estudo, testes pessoais e automação.  
A revenda, redistribuição ou publicação do script sem autorização não é permitida.  
O comprador assume responsabilidade pelo uso conforme os Termos de Serviço das plataformas envolvidas.
