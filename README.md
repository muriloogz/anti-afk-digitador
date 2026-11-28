# Digitador Anti-AFK (Windows)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-Win32_API-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-Tkinter-brightgreen?style=for-the-badge)

> 🔒 **Projeto Proprietário (Vitrine / Showcase):**  
> Este repositório serve como apresentação de portfólio da automação desktop. O código-fonte integral é mantido sob sigilo.

Utilitário desktop para Windows desenvolvido em Python puro que simula atividade do usuário em segundo plano de forma inteligente, evitando que o sistema entre em estado de suspensão ou ocioso (AFK).

---

## ✨ Funcionalidades

- **Interação com Bloco de Notas:** Abre automaticamente uma instância dedicada do Bloco de Notas (Notepad) para realizar digitação controlada.
- **Integração nativa com Win32 API:** Utiliza `ctypes` e a biblioteca `user32.dll` (`SendInput`, `EnumWindows`, `EnumChildWindows`) para enviar eventos de teclado e mouse diretamente ao sistema operacional sem depender de bibliotecas externas pesadas.
- **Intervalos Dinâmicos:** Intervalo configurável e aleatório para simular comportamento humano.
- **Interface Gráfica Simples:** Desenvolvida em Tkinter/ttk com botões de início e parada imediatos.

---

> Desenvolvido por **Murilo Gonzaga** para otimização de rotinas no Windows.
