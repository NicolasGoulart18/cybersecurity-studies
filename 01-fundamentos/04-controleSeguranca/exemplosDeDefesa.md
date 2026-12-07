# Defesa em Camadas (Defense in Depth - DiD)

Estratégia de segurança baseada na sobreposição de diferentes mecanismos de proteção. A ideia central é não depender de um único ponto de defesa: se uma camada for comprometida, as seguintes ainda contêm ou atrasam o ataque.

## Componentes da estratégia (DiD)

- **Prevenção:** Barreiras iniciais para impedir que o ataque aconteça.
- **Detecção:** Monitoramento e alertas para identificar atividades suspeitas ou violações.
- **Contenção:** Isolamento do incidente para limitar os danos e evitar propagação.

## Camadas de defesa e exemplos

- **Segurança física**
  - Trancas, cercas e câmeras de segurança
  - Controle de acesso a espaços críticos (salas de servidores, datacenters)

- **Perímetro de rede**
  - Firewalls e sistemas de detecção/prevenção de intrusão (IDS/IPS)
  - Bloqueio de acessos externos não autorizados

- **Rede interna**
  - Criptografia de dados em trânsito (TLS, VPN)
  - Controle de acesso interno via NAC e ACLs

- **Host (dispositivos)**
  - Antivírus/EDR e aplicação constante de patches (correções do sistema)
  - Prevenção de intrusão local no dispositivo

- **Dados**
  - Criptografia de dados em repouso
  - Gerenciamento de direitos digitais (DRM) e controle de vazamento

- **Educação do usuário**
  - Treinamento para identificar engenharia social e phishing
  - Fortalecimento da postura e cultura de segurança da equipe