# Checklist de Hardening Básico — Estações Windows 10/11

Este checklist reúne controles técnicos mínimos recomendados para reduzir a superfície de ataque em estações de trabalho corporativas.

## 1. Gestão de Identidade e Controle de Acesso (IAM)
- [ ] **Princípio do Menor Privilégio:** Usuários do dia a dia operam com conta **Padrão** (sem privilégios de Administrador local).
- [ ] **Conta Administrador Dedicada:** Conta administrativa separada e protegida por senha forte e exclusiva.
- [ ] **Bloqueio de Sessão:** Bloqueio automático de tela configurado após 5 minutos de inatividade.
- [ ] **Contas Inativas:** Revisão e desativação periódica de contas antigas ou temporárias.

## 2. Atualizações e Integridade do Sistema
- [ ] **Windows Update Ativo:** Atualizações críticas e de segurança habilitadas automaticamente.
- [ ] **Controle de Conta de Usuário (UAC):** Configurado no nível padrão ou superior para alertar sobre alterações no sistema.
- [ ] **Remoção de Softwares Desnecessários:** Desinstalação de aplicativos sem uso para reduzir vulnerabilidades conhecidas.

## 3. Proteção de Endpoint e Rede
- [ ] **Antivírus / EDR:** Microsoft Defender ativo, atualizado e com proteção em tempo real habilitada.
- [ ] **Firewall do Windows:** Ativo para todos os perfis de rede (Domínio, Privado e Público).
- [ ] **Criptografia de Disco:** BitLocker ativado em notebooks e dispositivos móveis corporativos.
- [ ] **Controle de Mídias Removíveis:** Restrição de execução automática (AutoPlay) para unidades USB.

## 4. Backup e Continuidade
- [ ] **Backup Periódico:** Cópias de segurança automatizadas em nuvem ou mídia externa isolada.
- [ ] **Teste de Restauração:** Validação periódica da integridade dos arquivos salvos.
