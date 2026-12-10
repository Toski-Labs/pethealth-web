---
title: Política de Privacidade
lead: Seus dados e os dos seus pets são seus. Aqui está, sem juridiquês, o que o Pawta guarda, por quê e o que você pode fazer.
updated: "10 de dezembro de 2026"
---

## Quem somos

A Toski Labs é o laboratório de apps responsável pelo Pawta e pelo tratamento dos dados descritos aqui. Contato: [toskilabs@gmail.com](mailto:toskilabs@gmail.com).

## O que coletamos

Só o necessário para o app funcionar e, no plano grátis, para mostrar anúncios:

- **Conta**
  Nome e e-mail que a Apple ou o Google compartilham quando você entra. Se você ocultar o e-mail na Apple, recebemos só um endereço de encaminhamento.
- **Seus contatos**
  Os contatos que você cadastra, como o veterinário, a clínica ou o pet shop: nome, tipo, telefone e endereço. Eles ficam na sua conta e valem para todos os seus pets.
- **Seus pets**
  O que você cadastra: nome, espécie, raça, nascimento, peso, vacinas, remédios, consultas e lembretes.
- **Assinatura**
  O status do seu plano, informado pela Apple. Nunca recebemos os dados do seu cartão.
- **Diagnóstico**
  Relatórios de falha (Firebase Crashlytics) e estatísticas de uso sem identificador de publicidade (Google Analytics for Firebase). As estatísticas mostram como o app é usado: as telas e as ações, o seu plano e resumos dos seus pets, como quantos são e de que espécies. Não levam nomes nem o que você escreve. Você pode desligá-las, veja Estatísticas de uso, abaixo.
- **Teste grátis**
  Quando um teste grátis do Plus começa, o app guarda no Keychain do iPhone uma marca com só duas informações: qual teste foi usado e o dia em que começou. Ela não tem nome, e-mail nem conta, não sai do aparelho e não vai para o iCloud. Serve para o mesmo iPhone não ganhar o teste de novo depois de apagar e instalar o app.
- **Anúncios**
  Só no plano grátis. O SDK do Google AdMob coleta identificadores técnicos do aparelho, as suas interações com os anúncios e, se você permitir, o identificador de publicidade do iPhone (IDFA). Os detalhes estão na seção Anúncios.

## Para que usamos

Para guardar e sincronizar seus dados entre aparelhos, enviar os lembretes que você criou, liberar os recursos do seu plano, corrigir falhas, responder quando você pede ajuda e, no plano grátis, mostrar anúncios.

Não vendemos seus dados e não usamos as informações dos seus pets para publicidade.

## Estatísticas de uso

As estatísticas de uso (Google Analytics for Firebase) nos ajudam a entender quais partes do app funcionam e quais precisam melhorar.

- **Ligadas por padrão**
  Você pode desligá-las a qualquer momento no app, em Ajustes › Dados e privacidade › Estatísticas de uso. A coleta para na hora.
- **Só as estatísticas**
  Desligar não muda os relatórios de falha (Firebase Crashlytics), que continuam para corrigirmos travamentos, nem os anúncios do plano grátis, que têm a própria escolha.
- **Vale para este aparelho**
  A escolha fica guardada no iPhone, com ou sem conta, e não passa para os seus outros aparelhos.

## Testes de venda e de preço

O Pawta testa jeitos diferentes de oferecer o Plus. Com o Firebase Remote Config e o Firebase A/B Testing (Google), cada instalação nova do app é sorteada para um grupo, que pode mudar a forma de venda do Plus, os limites do plano grátis ou a faixa de preço. O sorteio usa o identificador da instalação criado pelo Firebase, sem ligação com o seu nome ou e-mail.

O grupo fica guardado no iPhone e vai para as estatísticas de uso, para compararmos os grupos. Apagar o app apaga o grupo: uma nova instalação é sorteada de novo. Quem já assina continua com o plano que comprou.

## Onde seus dados ficam

O app guarda tudo primeiro no seu iPhone. Uma cópia fica no Google Firebase (Cloud Firestore), em servidores em São Paulo, para você não perder nada ao trocar de aparelho. Os lembretes são agendados no próprio iPhone.

## Anúncios

No plano grátis, com ou sem conta, o app tem anúncios discretos, nunca na tela inicial, em ações de saúde, em formulários nem na configuração inicial do app. O identificador de publicidade do iPhone (IDFA) só é usado pelos anúncios, e só se você permitir. Outros identificadores técnicos do aparelho vão para o Google para mostrar e medir os anúncios. Quem assina o Plus não vê anúncios.

- **Rede de anúncios**
  Os anúncios vêm do Google AdMob. O Google trata esses dados conforme a [Política de Privacidade do Google](https://policies.google.com/privacy?hl=pt-BR) e explica [como usa as informações dos apps que usam os serviços dele](https://policies.google.com/technologies/partner-sites?hl=pt-BR).
- **O que vai para o Google**
  Identificadores técnicos do aparelho, para mostrar e medir os anúncios, e as suas interações com eles, como ver ou tocar num anúncio. Nunca enviamos dados dos seus pets nem de saúde.
- **Identificador de publicidade do iPhone (IDFA)**
  Só é usado pelos anúncios, e só se você permitir no aviso de rastreamento do iOS.
- **Aviso de consentimento**
  Depois da configuração inicial do app, na primeira vez que um anúncio vai aparecer, o app mostra o aviso de rastreamento da Apple e, quando a lei do seu país exigir, o aviso de consentimento do Google.
- **Mudar a sua escolha**
  Rastreamento: nos Ajustes do iPhone, em Privacidade e Segurança › Rastreamento › Pawta. Consentimento: a qualquer momento, no app, em Ajustes › Privacidade dos anúncios.

## Com quem compartilhamos

Com os serviços que fazem o app funcionar e, no plano grátis, com o nosso parceiro de anúncios:

- **Google (Firebase)**
  Login, banco de dados, relatórios de falha, estatísticas de uso e configurações remotas (Remote Config e A/B Testing).
- **Apple**
  Login com a Apple, compras e assinaturas.
- **Seu calendário**
  Se você ligar a exportação (Plus), os eventos vão para o Calendário do iPhone ou o Google Agenda que você conectou. Os detalhes do Google Agenda estão na seção Dados do Google, abaixo.
- **Google AdMob (parceiro de anúncios)**
  Só no plano grátis, para mostrar e medir os anúncios. Não é necessário para o app funcionar. Os detalhes estão na seção Anúncios, acima.

## Dados do Google (Google Agenda)

O Pawta pode levar os lembretes dos cuidados do seu pet para o Google Agenda. É um recurso opcional do Pawta Plus: só funciona se você mesmo ligar, em Ajustes › Calendários conectados, e autorizar com a sua conta Google.

- **Uma permissão só**
  O app pede só o escopo `https://www.googleapis.com/auth/calendar.app.created`. Com ele, o Pawta cria na sua conta Google um calendário chamado "Pawta" e cria, muda e apaga eventos só nesse calendário. O app não vê nem lê os seus outros calendários nem os eventos deles.
- **O que o app envia ao Google**
  Os cuidados do seu pet que vão para a agenda: o título (o nome do cuidado e o do pet, como "Antipulgas · Paçoca"), a data e a hora, a repetição e o fuso horário. Nas notas, vai só a dose dos remédios ou, na previsão do cio, as datas estimadas. Cada evento leva também códigos técnicos para o app reencontrá-lo. Motivo de consulta, clínica, peso e o que você escreve nas observações não vão.
- **O que o app recebe do Google**
  Só o que está no calendário Pawta: o código do calendário e os eventos que estão nele, com os IDs, para o app atualizar e apagar cada um sem duplicar. Os eventos não ficam guardados no app nem nos nossos servidores. Mudanças feitas direto no calendário Pawta, e eventos criados à mão nele, são substituídas na atualização seguinte.
- **Onde fica o acesso**
  O acesso à sua conta Google fica só no Keychain do seu iPhone. O token e o e-mail da conta Google nunca vão para os nossos servidores. Na sua conta do Pawta, guardamos só o código do calendário Pawta, o modelo e um código do aparelho que envia os eventos, a data da conexão e as suas escolhas do que vai para a agenda.
- **Para que usamos**
  Só para mostrar os cuidados do seu pet no seu Google Agenda e mantê-los atualizados. Os dados do Google não são vendidos, não são usados para anúncios, não são passados a terceiros e não são usados para treinar modelos de inteligência artificial. O Pawta não gera imagens nem outros conteúdos com inteligência artificial.
- **Por quanto tempo**
  Os eventos ficam no calendário Pawta enquanto a conexão estiver ligada. Se o Plus acabar, eles ficam lá e param de ser atualizados. O acesso fica no iPhone até você desconectar, sair da conta do Pawta ou excluí-la.
- **Desligar e apagar**
  No app, em Ajustes › Calendários conectados, toque em Desconectar na linha do Google Agenda: o app apaga do seu Google Agenda o calendário Pawta e os eventos dele, revoga o acesso e apaga o token do iPhone. Você também pode revogar o acesso a qualquer momento em [myaccount.google.com/permissions](https://myaccount.google.com/permissions); nesse caso, o calendário Pawta fica no Google Agenda e você pode apagá-lo por lá. Ao excluir a conta do Pawta, o app apaga o calendário Pawta do Google Agenda e revoga o acesso; se não conseguir falar com o Google naquela hora (sem internet, por exemplo), o acesso sai do iPhone e o calendário pode ficar, e você o apaga pelo Google Agenda.

O uso e a transferência, pelo Pawta, de informações recebidas das APIs do Google para qualquer outro app seguem a [Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), incluindo os requisitos de Uso Limitado. No original, em inglês:

"Pawta's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements."

## Por quanto tempo

Guardamos seus dados enquanto sua conta existir. Itens que você apaga são removidos de vez em até 30 dias. Ao excluir a conta, apagamos tudo em até 30 dias. A marca do teste grátis fica só no iPhone, sem identificar você, e continua lá depois de excluir a conta ou apagar o app, para o teste não se repetir.

## Seus direitos

Pela LGPD, você pode pedir acesso, correção, portabilidade e exclusão dos seus dados, e saber com quem eles são compartilhados.

- **Excluir a conta**
  Direto no app, em Ajustes › Conta › Excluir conta.
- **Pedir uma cópia ou tirar dúvidas**
  Escreva para [toskilabs@gmail.com](mailto:toskilabs@gmail.com).

## Este site

O site do Pawta (pawta.toski-labs.com.br) não tem login, não usa cookies e não usa ferramentas de análise ou de publicidade.

- **Suas preferências**
  O tema e o idioma que você escolher ficam salvos só no seu navegador, para o site lembrar na próxima visita. Essa informação não sai do seu aparelho.
- **Datas especiais**
  Para saber quando mostrar o visual de datas como Halloween e Natal, o site consulta o Firebase Remote Config (Google) no máximo duas vezes por dia, depois que a página carrega. Para isso, o Firebase cria no navegador um identificador técnico, sem ligação com você nem com a sua conta do app. A resposta fica salva só no seu navegador.
- **Hospedagem**
  O site fica no Firebase Hosting (Google), que pode registrar dados técnicos de acesso, como o endereço IP, por segurança e para o site funcionar.

## Crianças

O Pawta é feito para adultos que cuidam de pets.

**No Brasil**, o app é só para maiores de 18 anos. Ele não é direcionado a crianças nem a adolescentes, os dois grupos que o Estatuto Digital da Criança e do Adolescente (ECA Digital, Lei nº 15.211/2025) protege, e não coletamos de propósito dados de menores de 18 anos.

**Nos Estados Unidos**, o app não é direcionado a menores de 13 anos, e não coletamos de propósito dados deles, como pede a COPPA. Por enquanto, a versão 1.0 está disponível só no Brasil.

O app não confere a idade de quem o usa. Se você é mãe, pai ou responsável e acha que um menor usou o Pawta, escreva para [toskilabs@gmail.com](mailto:toskilabs@gmail.com) e apagamos os dados.

## Mudanças nesta política

Se esta política mudar, atualizamos a data no topo da página e avisamos no app quando a mudança for importante.
