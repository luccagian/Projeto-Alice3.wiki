# Visão Geral do Projeto

O projeto Alice é um trabalho que tem como objetivo abordar alguns dos Objetivos de Desenvolvimento Sustentável em forma de uma animação.  
Neste trabalho é possível notar os objetivos de desenvolvimento 10 e 16, abordamos a a desigualdade de uma forma mais simples e lúdica para todas as idades e também falamos sobre paz e justiça.

# Storyboard

![WhatsApp Image 2025-11-05 at 19 41 12](https://github.com/user-attachments/assets/f93a302f-cabd-404e-b609-c6e43e37982d)

# Planejamento de implementação

Estrutura do trabalho

Fase 1 — Modelagem

Criar classe base Personagem com estado e métodos: andar(), pular(), falar(), virar(), expressar().

Criar o cenário e o HUD (legendas).

Encapsular atributos e expor getters/setters onde necessário.

Fase 2 — Organização de Cenas

Cena01_Abertura (quadros 1–2): apresentação e proposta (“prontos?”).

Cena02_Preparo (3–5): posicionamento, contagem, início.

Cena03_Acao (6–9): movimento, queda, reação (“você está bem?”).

Cena04_Desfecho (10–13): ajuda, retomada, “claro!”.

Cena05_Final (14–15): encerramento + risadas + pose final + movimento da câmera olhando para cima dando um ar de um final feliz.

Fase 3 — Implementação em Alice

myFirstMethod apenas orquestra.

Concorrência/paralelismo: doTogether/doInOrder e during.

Câmera: métodos utilitários orientTo() e travelTo().

Legendas/diálogos: falas via say() dos personagens.

Fase 4 — Áudio e polimento

Ajuste de tempos e olhares.

Transições de câmera.

Fase 5 — Persistência e estado

Variáveis globais: boolean ajudou, String ultimoDialogo.

Fase 6 — Testes e validação

Checklist funcional

Teste de timing: garantir que duração das animações é fixa

Correções finais

Entidades: tulio, lorenzo, amigoPanda, amigoMacaco, amigoTigre, cenário

Complexidade: Sequência com múltiplos objetos + câmera

Abstração: Classe Personagem com API genérica

Encapsulamento: Estado privado e métodos públicos

Modularização: CenaController, HUD

Hierarquia: Personagem → Tulio/Lorenzo/Amigos

Tipagem: Variáveis e parâmetros tipados

Herança: Reuso de andar/pular; especializações em falar

Polimorfismo: say() diferente por personagem

Concorrência: doTogether, during

Persistência: Variáveis de mundo usadas no fim

# Link para os vídeos 

Vídeo do trabalho:
https://youtu.be/Yece7uNkk3w

Vídeo explicando os conceitos usados no trabalho:
https://youtu.be/9n8iuzxR-c0