# Kubuntu Enterprise Deployment — 300+ Estações

Liderei a migração de **mais de 300 estações** para Kubuntu com Active Directory. A imagem de referência padronizou a instalação. O desafio após a clonagem foi dar uma identidade própria a cada estação antes de distribuir as políticas do setor.

[Estudo de caso no portfólio](https://lteodoro780.github.io/casos/migracao-kubuntu.html) · [Critérios de aceite e reversão](#aceite-e-reversão)

## 1. Implantação em massa (Rescuezilla)

Uma imagem de referência do Kubuntu, já configurada e testada, foi clonada para as estações via **Rescuezilla**, permitindo replicar a instalação em volume sem precisar reinstalar manualmente máquina por máquina.

Fluxo geral:

```text
1. Instalar e configurar uma máquina de referência (golden image)
2. Capturar a imagem com Rescuezilla
3. Restaurar a imagem nas demais estações via boot USB/rede
4. Rodar script de pós-implantação (hostname + join no domínio)
```

## 2. Integração com Active Directory (CID)

A integração com o domínio AD — incluindo suporte a GPO no Linux — foi feita usando a ferramenta **CID** (disponível no SourceForge), que permite que estações Linux recebam políticas de grupo de forma similar a estações Windows.

Com isso foi possível aplicar centralmente:

- Instalação e atualização de antivírus (Kaspersky);
- Atualização de sistema via mirror apt interno;
- Configuração de impressoras via CUPS.

## 3. Script de hostname — resolvendo conflito de DHCP

### Problema

A imagem clonada replicava o **mesmo hostname** em todas as máquinas restauradas, causando conflito no servidor DHCP (múltiplos hosts tentando se registrar com o mesmo nome).

### Solução

Um script Bash, disparado via GPO (CID) logo após a finalização da instalação, gerava um **hostname único por máquina**, baseado na VLAN do setor + final do IP atribuído.

### Como adaptar a regra com segurança

A associação entre setor e terceiro octeto era uma convenção local. Uma VLAN não pode ser inferida de um endereço IPv4 em qualquer rede. Em uma máquina com Wi-Fi e cabo, a ordem de saída de `hostname -I` é insuficiente para escolher a interface de gestão.

Para reproduzir a **seleção** em laboratório, use a interface prevista no inventário e um destino de teste da rede gerenciada. A consulta abaixo exibe a rota escolhida pelo sistema. Substitua o endereço documental antes do teste.

```bash
ip -4 route get 192.0.2.10
```

Confira os campos `dev` e `src` e compare-os com a interface e a sub-rede previstas para o equipamento. Se a rota usar Wi-Fi, VPN ou outra interface imprevista, interrompa o lote e revise o roteamento. Mesmo com a interface certa, confirme a unicidade no inventário, AD e DNS antes de renomear. Se o DHCP for dinâmico, mantenha uma associação persistente entre o equipamento e o nome aprovado para evitar renomeações na troca de endereço.

## 4. Antivírus via GPO (Kaspersky)

A instalação e as políticas do Kaspersky foram distribuídas via GPO (CID), aplicando configuração padrão a todas as estações do domínio sem intervenção manual por máquina.

## 5. Atualização de sistema via mirror apt interno

As estações foram configuradas para apontar para um **mirror apt interno**, em vez do repositório público, permitindo:

- Atualizações mais rápidas (rede local);
- Controle centralizado de quais pacotes/versões são distribuídos;
- Redução de uso de banda externa.

```bash
# Exemplo de sources.list apontando para mirror interno (exemplo fictício)
deb http://mirror.example.local/ubuntu focal main restricted universe multiverse
```

## 6. Impressoras via CUPS + GPO

A configuração de impressoras seguiu uma lógica parecida com a do hostname: um script disparado via GPO identificava o setor/VLAN da máquina e configurava automaticamente a impressora correta via **CUPS**, sem necessidade de configuração manual pelo usuário final.

## Resultado

- Mais de 300 estações migradas para Kubuntu e padronizadas com software livre.
- Antivírus, atualizações e impressoras centralizados e automatizados via GPO.
- Conflito de hostname/DHCP identificado e resolvido via automação.

## Aceite e reversão

Roteiro recomendado para repetir a implantação. Os itens abaixo são critérios para um novo lote, sem atribuir medições retrospectivas à migração.

| Etapa | Critério para avançar | Evidência a registrar |
| --- | --- | --- |
| Antes da clonagem | Dados do usuário preservados, imagem anterior disponível e restauração testada em uma máquina piloto | Identificador da imagem e resultado da restauração |
| Primeiro boot | Interface e endereço previstos, nome único e resolução DNS consistente | Resultado da conferência antes e depois de reiniciar |
| Domínio | Usuário de teste entra no domínio, recebe as políticas do setor e não ganha permissões extras | Resultado do login e das políticas esperadas |
| Serviços | Mirror responde, agente de proteção está ativo e a fila CUPS correta imprime uma página de teste | Resultado por serviço, máquina e lote |

**Quando parar.** Se um critério falhar no piloto, suspenda a expansão. Registre o erro, a versão da imagem e a última etapa bem-sucedida. Preserve arquivos alterados desde a clonagem.

**Como voltar.** Para uma falha isolada de política, reverta a alteração no grupo piloto e repita o teste. Se a imagem estiver comprometida, confirme a identidade do equipamento e o disco de destino antes de restaurar a cópia validada. Recupere os dados do usuário e reconcilie nome, vínculo ao domínio e DNS com o inventário anterior. Repita o aceite e só retome o lote após corrigir a causa e validar um novo piloto.

## Observações de segurança

- Hostnames, IPs, VLANs e nomes de domínio neste documento são ilustrativos — não refletem a rede real da instituição.
- Scripts foram adaptados para fins de portfólio, mantendo a lógica real sem expor dados institucionais.
