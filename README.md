# Corte Fino Barbearia

Site-modelo de barbearia com agendamento online, criado para portfólio. A vitrine é pública (sem login): serviços com preço e duração, barbeiros, endereço e horários de funcionamento visíveis para qualquer visitante.

## O que o site faz

- **Vitrine pública:** capa da barbearia, serviços com preço e duração, equipe de barbeiros, endereço fictício e horários (segunda a sábado, das 9h às 19h).
- **Agendamento em passos:** serviço → barbeiro → dia e hora → nome e telefone, com confirmação na hora e número de agendamento sequencial (a partir do nº 501).
- **Horários inteligentes:** grade de 30 em 30 minutos, sem domingo e sem horários no passado; horários já ocupados pelo barbeiro escolhido aparecem indisponíveis (na opção "sem preferência", o horário só fecha quando todos os barbeiros estão ocupados).
- **Área do dono:** pelo link "Meus agendamentos" no rodapé, dá para ver todos os agendamentos salvos e cancelar um deles, liberando o horário.
- Tudo roda no navegador: os agendamentos ficam salvos no `localStorage` do aparelho.

## Serviços do modelo

| Serviço | Preço | Duração |
|---|---|---|
| Corte | R$ 45,00 | 40 min |
| Barba | R$ 35,00 | 30 min |
| Corte + Barba | R$ 70,00 | 1h |
| Coloração | R$ 80,00 | 1h |
| Sobrancelha | R$ 20,00 | 15 min |

Barbeiros fictícios: Rafael "Rafa" (degradê), Diego (barba e barboterapia) e Lucas (coloração e platinado), além da opção "sem preferência".

## Tecnologias

HTML, CSS e JavaScript puro, em um único arquivo (`index.html`), sem dependências externas. Layout responsivo, pensado primeiro para celular.

## Como rodar

Abra o arquivo `index.html` em qualquer navegador (duplo clique no arquivo ou arraste para uma janela do navegador). Não precisa de servidor nem de instalação.

> Barbearia fictícia, criada apenas como demonstração. Nenhum agendamento feito no site é real.
