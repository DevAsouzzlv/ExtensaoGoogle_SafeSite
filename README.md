# 🛡️ Safe-Site

**Safe-Site** é uma extensão para Google Chrome desenvolvida para monitorar e validar a segurança de sites em tempo real. Através de uma análise multidimensional, a extensão atribui uma pontuação de confiança para ajudar usuários a evitarem ambientes maliciosos.

---

## 📊 Sistema de Pontuação (Score)

O funcionamento é baseado em um sistema de "saúde do site". Cada domínio visitado começa com **100 pontos**. Para cada falha detectada nas 4 verificações principais, a pontuação é reduzida, alterando a cor do alerta no popup:

* 🟢 **100 Pontos (Verde):** Site Seguro. Passou em todos os critérios.
* 🟡 **60 Pontos (Amarelo):** Atenção. O site falhou em verificações importantes.
* 🔴 **40 Pontos ou menos (Vermelho):** Perigo. Site altamente suspeito ou inseguro.

---

## ✅ As 4 Verificações de Segurança

A lógica de segurança está concentrada no diretório `utils/` e avalia:

1.  **Protocolo HTTPS:** Garante que a conexão seja criptografada.
2.  **Reputação de API:** Consulta serviços externos (via `api-service.js`) para verificar blacklists.
3.  **Análise de Scripts:** Verifica a presença de códigos maliciosos conhecidos.
4.  **Heurística de URL:** Detecta domínios clonados ou typosquatting (ex: g00gle.com).

---

## 📂 Estrutura do Projeto

De acordo com a arquitetura atual:

* **`icons/`**: Armazena os assets visuais da extensão.
* **`popup/`**: Contém a interface visual (HTML/CSS) e a lógica de exibição (`popup.js`).
* **`utils/`**: Scripts modulares de suporte:
    * `api-service.js`: Comunicação com APIs externas de segurança.
    * `security-checks.js`: Funções lógicas para os 4 pilares de verificação.
* **`background.js`**: Service worker que gerencia os eventos do navegador e coordena o score.
* **`manifest.json`**: Arquivo de configuração da extensão (Manifest V3).

---

## 🚀 Como Instalar (Modo Desenvolvedor)

1.  Clone este repositório ou baixe o ZIP.
2.  No Chrome, acesse o endereço: `chrome://extensions/`.
3.  No canto superior direito, habilite o **"Modo do desenvolvedor"**.
4.  Clique em **"Carregar sem compactação"**.
5.  Selecione a pasta raiz do projeto (**SAFE-SITE**).

---

## 🛠️ Tecnologias

* **JavaScript (ES6+)**
* **Chrome Extension API (V3)**
* **HTML5 & CSS3**

---
**Desenvolvido por [Seu Nome]**
