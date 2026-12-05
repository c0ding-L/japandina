# Grilling report — 0001-foundation

> G1 — validé par le fondateur le 2026-12-05. [HUMAIN] decisions signed: D1, D2,
> D3, D6, D7, D10 (replaced by D21), D20, D21, D23, D24, D25, D26, D29, D31, D34,
> D35, D37, D39, D40, D41, D63, D67, D68, D82, D86, D116, D119, D129, D130, D131,
> D136, D137, D153.
> G1 — D164 (cancellation review) validé par le fondateur le 2026-12-05.

> Status: Relay contract — grilling complete (topic 1 and its follow-ups,
> D1–D41; topic 2, D39 and D42–D60; topic 3a, D61–D97: stock, validation, order
> statuses, WhatsApp orders, notifications; topic 3b, D98–D137: unconfirmed
> orders, buyer account, reviews, warranty, terms and personal data, sample data,
> edge cases; topic 3c, D139–D150: sample data removal, actors, glossary terms,
> and the reopening criterion of R3; critical review follow-ups, D152–D160;
> cancellation review, D161–D165).
> Final review done: stale references are
> corrected by "Update after the final review" lines, the interpretations they
> follow are unchanged. `GLOSSARY.md` written after the human's « oui » (Q151).
> No blocking open question remains: OQ1, OQ12–OQ16 and OQ19–OQ21 are for
> `/architect` and `/scope`; OQ22 is business, non-blocking.
> Next numbers: Q165, D166, OQ23, H20, R4. Latest handoff:
> `docs/handoff/2026-12-05-0001-foundation-grilling-closed.md` (before it:
> `docs/handoff/2026-12-05-0001-foundation-grilling-topic-3a.md`). Paused with a
> handoff: `docs/handoff/2026-12-05-0001-foundation-grilling-topic-2.md` (first
> pause: `docs/handoff/2026-12-05-0001-foundation-grilling.md`).
> Branch: `feature/0001-foundation`. Classification: unknown domain.
> Input: `docs/inputs/japandina-build-plan-v1.0.md` (starting point only; no rule
> from it is accepted unless confirmed below).
> Documents read before grilling: the build plan only. No `GLOSSARY.md`,
> `docs/adr/` or `docs/specs/` existed.

## How to read this report

- Each decision gives: the original question (French, copied from the grilling),
  the human answer quoted exactly (French), and, when the answer is a letter, the
  full text of the chosen option (French, copied from the question). The
  interpretation is a separate field, in English.
- Identifiers are stable and never reused. `Qn` is the number of the question
  asked during the grilling (used as the decision source). Open questions use
  `OQn` so they do not collide with `Qn`.
- Source of every decision below: Human (Qn). [HUMAIN] marks a decision with
  financial impact.
- Correction after D148 and the glossary (final review): the business term for
  the person who buys is « client » / « cliente », code name `Customer`.
  « Acheteuse » in quotes, and "buyer" in English interpretations, name that same
  actor; quotes and interpretations stay as written. [HUMAIN] also marks
  decisions with legal impact (D116, D119), as their own lines say.
- Correction after the critical review: some decisions now have the source
  "Deduced" (the rules cited in brackets), confirmed by the human where stated
  (D158a–D158c), or not asked (D159, D160).

## Decisions

### Topic 1 — Money collection, payouts, returns, delivery

**D1** — Source: Human (Q1). [HUMAIN]
- Question (Q1): « Qui encaisse l'argent d'une commande qui contient des produits de plusieurs vendeuses ? »
- Answer: « A. Caisse centrale, le reversement se fera entre l'admin ou le gérant (moi) et les vendeuses (donc hors du système) »
- Chosen option (A): « Caisse centrale. Japandina reçoit tout le paiement de la commande. Elle reverse ensuite à chaque vendeuse sa part, à la main. Le reversement devient une notion à tracer (qui, combien, quand, pour quels articles). »
- Interpretation: Japandina collects the full payment of every order (central collection). Payouts to sellers happen outside the application, between the admin/manager and each seller.

**D2** — Source: Human (Q2). [HUMAIN]
- Question (Q2): « Que doit savoir l'application sur ce qui revient à chaque vendeuse ? »
- Answer: « C. »
- Chosen option (C): « Le dû et un enregistrement manuel. Comme B, et l'admin note dans l'application qu'un reversement a été fait : montant, date, moyen. L'argent circule toujours hors de l'application. Le solde restant à reverser devient visible, pour toi et éventuellement pour la vendeuse. »
- Option B, referenced by C: « Le dû seulement. L'application montre, par vendeuse, ce que ses articles vendus ont rapporté sur une période. Elle n'enregistre pas les reversements. »
- Interpretation: the application computes each seller's amount due from her sold items; the admin manually records each payout made outside the application (amount, date, means); the remaining balance to pay out is visible. Who sees the balance (admin only, or each seller for her own) is not decided (see OQ3).
- Update after the final review (stale reference, interpretation above unchanged): OQ3 is resolved by D59: the admin sees every balance; each seller sees their own, without payout details.

**D3** — Source: Human (Q3). [HUMAIN]
- Question (Q3): « À quel moment un article vendu compte-t-il dans ce qui est dû à sa vendeuse ? »
- Answer: « E. »
- Chosen option (E): « Livré, payé, et délai de retour écoulé. Comme D, une fois passé un délai de retour (sa durée serait décidée plus tard). »
- Option D, referenced by E: « Livré et payé. L'article compte seulement quand il est à la fois livré et payé. »
- Interpretation: an item counts only once it is delivered, its payment has been received by Japandina, and the return window has elapsed.

**D4** — Source: Human (Q4).
- Question (Q4): « Qu'est-ce qu'un retour en V1, et pour quels motifs l'acheteuse peut-elle en faire un ? »
- Answer: « B. »
- Chosen option (B): « Retour pour défaut seulement. Le retour est accepté seulement si l'article est défectueux, abîmé, non conforme à sa fiche, ou si ce n'est pas le bon article. »
- Interpretation: a return is accepted only for a defective, damaged, non-conforming (vs. its product page) or wrong item. No return without a reason.

**D5** — Source: Human (Q5).
- Question (Q5): « Qui décide qu'une demande de retour est fondée ? »
- Answer: « A. »
- Chosen option (A): « L'admin seul. Toi (ou le gérant) décides. La vendeuse est informée. »
- Interpretation: the admin alone decides; the seller is informed.

**D6** — Source: Human (Q6). [HUMAIN]
- Question (Q6): « Quand un retour est accepté, qu'obtient l'acheteuse ? »
- Answer: « A. »
- Chosen option (A): « Le remboursement seulement. L'acheteuse est remboursée du prix de l'article. »
- Interpretation: refund of the item's price only. No exchange, no store credit. Delivery fees are refunded only when the whole order is returned (D23).

**D7** — Source: Human (Q7). [HUMAIN]
- Question (Q7): « Comment le remboursement est-il fait ? »
- Answer: « A. Si c'est un paiement en espèces, on confirmera avec l'acheteuse par quel moyen elle veut qu'on lui rembourse »
- Chosen option (A): « Par l'application. L'application déclenche le remboursement par le moyen de paiement d'origine (Wave, Orange Money, carte), via le prestataire. Cela suppose que chaque prestataire le permette, ce que je vérifierais. »
- Interpretation: the application triggers the refund through the original payment provider. For a cash payment, the refund means is agreed with the buyer.
- Correction after D39 (validated by the human): the rule applies to Wave and Orange Money. The bank card cited in the chosen option is moot in V1 (D39, H9).
- Update after the critical review (interpretation above unchanged): a failed or refused Wave / Orange Money refund leaves the return "to be refunded"; the admin refunds outside the application by an agreed means and records it (D154).

**D8** — Moved to open question OQ2 (not a decision while V1 payment methods are undecided). Kept here so the numbering stays stable. Moot by D39 (no bank transfer in V1), see R2 (validated by the human).

**D9** — Source: Human (Q9).
- Question (Q9): « Le remboursement d'une acheteuse qui a payé en espèces est-il enregistré dans l'application ? »
- Answer: « A. Oui »
- Chosen option (A): « Oui. L'admin enregistre le remboursement : montant, date, moyen convenu. Le retour reste « à rembourser » tant que rien n'est enregistré. »
- Interpretation: the admin records the cash refund (amount, date, agreed means). The return stays "to be refunded" until it is recorded.

**D10** — Source: Human (Q10, revised by Q21). [HUMAIN]
- Question (Q10): « À quel moment un paiement en espèces à la livraison est-il considéré comme reçu par Japandina ? »
- First answer, replaced: « A. Remise au livreur »
- First chosen option (A), replaced: « À la remise au livreur. Le paiement est reçu quand l'acheteuse remet l'argent à la personne qui livre. La livraison et le paiement sont alors enregistrés ensemble. »
- Revised by D21 (see there for the quoted answer).
- Interpretation (current): a cash-on-delivery payment counts as received when the cash reaches the admin and the admin records it.

**D11** — Source: Human (Q11).
- Question (Q11): « Les produits du fondateur sont-ils traités comme ceux d'une vendeuse ? »
- Answer: « A. Comme un vendeur »
- Chosen option (A): « Comme une vendeuse. Le fondateur est une vendeuse parmi les autres. Ses produits lui sont rattachés, et l'application calcule son dû et son solde comme pour les autres. »
- Interpretation: the founder is a seller like the others; his amount due and balance are computed the same way.

**D12** — Source: Human (Q12).
- Question (Q12): « Les frais de livraison payés par l'acheteuse entrent-ils dans le dû d'une vendeuse ? »
- Answer: « C. »
- Chosen option (C): « À celui ou celle qui livre. Si une vendeuse livre elle-même, les frais entrent dans son dû. »
- Interpretation: delivery fees go to whoever delivers. With D15 (sellers never deliver), they go to the courier and never enter a seller's amount due. No free delivery in V1 (D22).

**D13** — Source: Human (Q13, revised during the grilling).
- Question (Q13): « Qui livre une commande ? »
- First answer, replaced: « A »
- First chosen option (A), replaced: « Chaque vendeuse ses articles. Chaque vendeuse livre elle-même ses propres articles. Une commande à trois vendeuses donne donc trois livraisons. »
- Answer (revised): « Si une acheteuse commande des produits de deux vendeuses, on va s'arranger à ce que le livreur récupère les produits des deux vendeuses donc ce sera juste une livraison »
- Interpretation: one order is one delivery, made by a courier who picks up the items at each seller concerned and delivers the buyer once.

**D14 / Q14 — withdrawn.** Q14 (« Comment l'acheteuse paie-t-elle la livraison d'une commande à plusieurs vendeuses ? ») became moot after the revision of D13 (one delivery per order). Never answered; the number is not reused.

**D15** — Source: Human (Q15).
- Question (Q15): « Qui est le livreur ? »
- Answer: « A »
- Chosen option (A): « Un livreur extérieur. C'est une personne qui n'est ni vendeuse ni admin (indépendant, coursier…). L'admin le choisit pour chaque commande. Une vendeuse ne livre jamais. »
- Interpretation: an external person, neither seller nor admin, chosen by the admin for each order. A seller never delivers.

**D16** — Source: Human (Q16).
- Question (Q16): « Le livreur a-t-il un accès à l'application ? »
- Answer: « A. Pas d'accès »
- Chosen option (A): « Pas d'accès. Le livreur prévient l'admin hors de l'application (WhatsApp, appel). L'admin enregistre la livraison et, en paiement à la livraison, l'encaissement des espèces. »
- Interpretation: the courier has no account. He notifies the admin outside the application; the admin records the delivery and, for cash on delivery, the cash collection.

**D17** — Source: Human (Q17).
- Question (Q17): « Ce qui se passe entre Japandina et le livreur est-il suivi dans l'application ? »
- Answer: « A. »
- Chosen option (A): « Rien n'est suivi. Les comptes avec le livreur se font entièrement hors de l'application. »
- Interpretation: fees owed to the courier and cash held by the courier are settled entirely outside the application.

**D18** — Source: Human (Q18).
- Question (Q18): « Quand commence le délai de retour, et combien de temps dure-t-il ? »
- Answer (start): « A, à la livraison »
- Chosen option (A): « À la livraison, telle que l'admin l'enregistre (D16). »
- Answer (duration): « 24h »
- Answer (status of the value): « Décidée »
- Interpretation: the return window starts at delivery and lasts 24 hours; the duration is a decided rule, not a provisional value. It runs from the time the admin records the delivery (D32).

**D19** — Source: Human (Q19).
- Question (Q19): « Une demande de retour faite dans les 24 h, mais jugée plus tard, bloque-t-elle le dû de la vendeuse ? »
- Answer: « A. Bloque le dû »
- Chosen option (A): « La demande bloque le dû. Une demande faite dans le délai suspend l'entrée de l'article dans le dû jusqu'à la décision de l'admin. Si le retour est refusé, l'article entre dans le dû. S'il est accepté, il n'y entre jamais. »
- Interpretation: a request made within the window suspends the item's entry into the amount due until the admin decides. Refused → the item enters the amount due; accepted → it never does.

### Topic 1 — Follow-up questions

**D20** — Source: Human (Q20). [HUMAIN]
- Question (Q20): « Le dû d'une vendeuse vaut-il le prix complet de ses articles vendus ? »
- Answer: « A. Prix complet »
- Chosen option (A): « Prix complet. Le dû vaut le prix complet des articles. Japandina ne garde rien. »
- Interpretation: a seller's amount due is the full price of her sold items; Japandina keeps no commission. Exception: refunded delivery fees (D24).
- Deduced (D20 + D1): payment provider fees are borne by Japandina.

**D21** — Source: Human (Q21). [HUMAIN] Revises D10.
- Question (Q21): « Que se passe-t-il si le livreur ne remet pas à Japandina les espèces d'une commande ? »
- Answer: « C. »
- Chosen option (C): « On revient sur D10. Un paiement en espèces compte comme reçu seulement quand l'argent arrive chez l'admin, qui l'enregistre. »
- Interpretation: a cash-on-delivery payment counts as received only when the cash reaches the admin and the admin records it. For such an order, delivery and payment are two separate facts, both recorded by the admin; with D3 the item enters the amount due once both are recorded and 24 h have passed since the recorded delivery. D17 is unchanged: only the arrival of an order's cash is recorded, not the courier's accounts.
- Update after the critical review (interpretation above unchanged): cash never handed over by the courier is the seller's loss: the item never enters the amount due (D153).

**D22** — Source: Human (Q22).
- Question (Q22): « Quand la livraison est offerte, qui paie le livreur ? »
- Answer: « On décidera ça dans la v2, dans la v1 pas de livraison offerte »
- Interpretation: no free delivery in V1; the buyer always pays delivery fees. Who pays the courier when delivery is free is deferred (R1).

**D23** — Source: Human (Q23). [HUMAIN]
- Question (Q23): « Quand un retour est accepté, l'acheteuse récupère-t-elle aussi les frais de livraison qu'elle a payés ? »
- Answer: « B. + Par contre si au moins un article n'est pas retourné, on ne le rembourse pas les frais de livraison »
- Chosen option (B): « Le prix de l'article et les frais de livraison. L'acheteuse récupère aussi les frais de livraison de la commande. Pour une commande dont un seul article est retourné, il faudra une règle de partage. »
- Interpretation: delivery fees are refunded only when every item of the order is returned and accepted. If at least one item is kept, only the price of the returned items is refunded; no fee split. Edge case to confirm: items returned one after the other within the window (OQ6).
- Update after the final review (stale reference, interpretation above unchanged): OQ6 is resolved by D130: once every item has been refunded, even through separate requests, the delivery fees are refunded too.

**D24** — Source: Human (Q24). [HUMAIN]
- Question (Q24): « Quand les frais de livraison sont remboursés à l'acheteuse, qui en supporte le coût ? »
- Answer: « C. »
- Chosen option (C): « Les vendeuses de la commande. Le montant est retiré de leur dû. Cela touche à D20. »
- Interpretation: refunded delivery fees are deducted from the amount due of the order's sellers. This is an explicit exception to D20, not a contradiction. Since the whole order was returned, its items never entered the amount due (D19): the deduction applies to the seller's other amounts due (see D26).

**D25** — Source: Human (Q25). [HUMAIN]
- Question (Q25): « Comment les frais de livraison remboursés sont-ils répartis entre les vendeuses d'une commande ? »
- Answer: « A. Parts égales »
- Chosen option (A): « Parts égales. Ici, 1 000 FCFA chacune. »
- Interpretation: refunded delivery fees are split in equal shares between the order's sellers. Remainder of an uneven split: OQ4.
- Update after the final review (stale reference, interpretation above unchanged): OQ4 is resolved by D129: each share is rounded up to the whole franc; Japandina keeps the excess.

**D26** — Source: Human (Q26). [HUMAIN]
- Question (Q26): « Le solde d'une vendeuse peut-il devenir négatif ? »
- Answer: « A »
- Chosen option (A): « Oui. Le solde devient négatif. La somme est retenue sur ses dus futurs. Elle peut aussi la régler à Japandina hors de l'application, ce que l'admin enregistre. »
- Interpretation: a seller's balance may be negative; it is offset against her future amounts due, or she settles it outside the application and the admin records the settlement.

**D27** — Source: Human (Q27).
- Question (Q27): « Qui récupère l'article retourné chez l'acheteuse, et qui paie ce déplacement ? »
- Answer: « B. L'acheteuse »
- Chosen option (B): « L'acheteuse. Elle rapporte l'article elle-même (chez la vendeuse, chez l'admin ou à un point convenu). »
- Interpretation: the buyer brings the returned item back herself, by her own means and at her own cost. No courier is sent; the trip-cost sub-question is moot.

**D28** — Source: Human (Q28).
- Question (Q28): « Où l'acheteuse rapporte-t-elle l'article ? »
- Answer: « A. »
- Chosen option (A): « Chez la vendeuse de l'article. »
- Interpretation: the buyer brings the returned item to its seller.

**D29** — Source: Human (Q29). [HUMAIN]
- Question (Q29): « À quel moment l'acheteuse est-elle remboursée ? »
- Answer: « B. »
- Chosen option (B): « Après le retour de l'article. Le remboursement attend que l'article soit rendu à la vendeuse. Il faudra alors savoir qui enregistre ce retour : la vendeuse dans l'application, ou l'admin après l'avoir appris de la vendeuse. »
- Interpretation: the refund is triggered only once the item has been handed back to its seller.

**D30** — Source: Human (Q30).
- Question (Q30): « Qui enregistre que l'article a été rendu à la vendeuse ? »
- Answer: « B. »
- Chosen option (B): « L'admin, après que la vendeuse l'a prévenu hors de l'application. »
- Interpretation: the seller notifies the admin outside the application; the admin records that the item was handed back. That record triggers the refund (D29).

**D31** — Source: Human (Q31). [HUMAIN]
- Question (Q31): « Que se passe-t-il si l'acheteuse ne rapporte jamais l'article ? »
- Answer: « B. »
- Chosen option (B): « Un délai de restitution. Passé un délai après l'acceptation (sa durée serait à fixer), le retour est annulé, l'article entre dans le dû et l'acheteuse n'est pas remboursée. »
- Question (Q31, follow-up): « Combien de temps l'acheteuse a-t-elle pour rapporter l'article, à compter de l'acceptation du retour par l'admin ? Cette valeur est-elle décidée ou provisoire ? »
- Answer: « 24h définitif »
- Interpretation: the buyer has 24 hours from the admin's acceptance of the return (time of recording) to bring the item to its seller. Past that, the return is cancelled, the item enters the amount due and the buyer is not refunded. Decided value.

**D32** — Source: Human (Q32). Confirms D18.
- Question (Q32): « Le délai de retour de 24 h (D18) se compte-t-il à partir de l'heure réelle de la livraison, ou de l'heure à laquelle l'admin l'enregistre ? »
- Answer: « A. Enregistrement »
- Chosen option (A): « L'heure d'enregistrement. Le délai part du moment où l'admin enregistre la livraison. C'est ce que disait l'option choisie à Q18. »
- Interpretation: the 24 h return window starts when the admin records the delivery.

**D33** — Source: Human (Q33, revised by the clarification of Q35).
- Question (Q33): « Une commande peut-elle être annulée avant la livraison, et par qui ? »
- First answer, replaced: « B. L'admin seul »
- First chosen option (B), replaced: « L'admin seul. L'admin annule, à la demande de l'acheteuse ou de sa propre initiative (rupture de stock, acheteuse injoignable…). »
- Clarification question (Q35): « Peux-tu me dire laquelle de ces lectures est la bonne, ou en formuler une autre ? », after the answer « Non, j'avais dit que l'acheteuse ne pouvait pas annuler la commande une fois passée, seule l'admin peut le faire »
- Answer (revised): « A. »
- Chosen reading (A): « L'acheteuse ne peut même pas *demander* une annulation : une commande passée n'est annulée que pour une raison venant de Japandina (rupture, acheteuse injoignable…). D33 doit alors être corrigé dans ce sens. »
- Interpretation: only the admin cancels an order, before delivery, and only for a reason on Japandina's side (stock-out, buyer unreachable…). The buyer can neither cancel nor request a cancellation.
- Update after the critical review (interpretation above unchanged): D38, D41, D98 and D132 are explicit exceptions to this rule (D158a).
- Update after the cancellation review (interpretation above unchanged): an order picked up but not delivered for a reason not coming from the customer is also cancelled by the admin (D163).

**D34** — Source: Human (Q34). [HUMAIN]
- Question (Q34): « Quand une commande déjà payée en ligne est annulée, qu'est-ce qui est remboursé ? »
- Answer: « Le prix des articles seulement, le déplacement du livreur pourra être géré hors du système, via une négocation avec le livreur »
- Interpretation: when an order paid online is cancelled, the buyer is refunded the items' price only; delivery fees are not refunded. What the courier gets for a trip made or not is negotiated with him outside the application (in line with D17).

**D35** — Source: Human (Q35, reformulated). [HUMAIN] Confirms D34.
- Question (Q35, initial): « La règle D34 s'applique-t-elle aussi quand l'annulation ne vient pas de l'acheteuse ? » — led to the clarification recorded in D33.
- Question (Q35, reformulated): « Quand l'admin annule une commande payée en ligne, l'acheteuse récupère-t-elle aussi les frais de livraison ? »
- Answer: « A. Non, jamais »
- Chosen option (A): « Non, jamais. D34 reste tel quel : seul le prix des articles est remboursé, quelle que soit la raison. »
- Interpretation: on any cancellation of an order paid online, delivery fees are never refunded, whatever the reason.

**D36** — Source: Human (Q36).
- Question (Q36): « L'admin peut-il annuler une partie seulement d'une commande ? »
- Answer: « A. Toute la commande »
- Chosen option (A): « Non, toute la commande. L'admin annule la commande entière. L'acheteuse peut repasser une commande sans l'article manquant. »
- Interpretation: a cancellation always covers the whole order; no partial cancellation.

**D37** — Source: Human (Q37). [HUMAIN]
- Question (Q37): « Que se passe-t-il quand l'acheteuse refuse la commande au moment de la livraison, ou qu'elle est absente ? »
- Answer: « C. »
- Chosen option (C): « Pas de remboursement en cas de refus. Si l'acheteuse refuse sans motif une commande payée en ligne, elle n'est pas remboursée. Un refus pour un motif de retour (D4), comme un article abîmé ou le mauvais article, suit les règles de retour. »
- Interpretation: an order paid online and refused at delivery without a reason is not refunded; the items are left with the buyer and this counts as a normal delivery (D40). A refusal for a return reason (D4) follows the return rules. How the return window (D18, which starts at a recorded delivery) applies to an item refused at the door: OQ7.
- Update after the final review (stale reference, interpretation above unchanged): OQ7 is resolved by D131 (online payment) and D132 (cash on delivery).

**D38** — Source: Human (Q38).
- Question (Q38): « Et quand la commande est payable à la livraison et que l'acheteuse la refuse sans motif, ou est absente ? »
- Answer: « A et C »
- Chosen option (A): « Annulation par l'admin. La commande est annulée (D33) et les articles retournent chez les vendeuses. L'acheteuse ne doit rien, et le déplacement du livreur se règle hors de l'application. »
- Chosen option (C): « L'acheteuse est restreinte. Comme A ou B, et l'acheteuse ne peut plus commander en paiement à la livraison, par exemple après un premier refus. Cela suppose de pouvoir la reconnaître : la question du compte acheteuse viendra au sujet 3. »
- Question (Q38, follow-up): « À partir de combien de refus une acheteuse perd-elle le paiement à la livraison, et une absence compte-t-elle comme un refus ? Le seuil est-il décidé ou provisoire ? »
- Answer: « Dès le 1er refus »
- Question (Q38, last): « Une absence de l'acheteuse à la livraison compte-t-elle comme un refus, et ce seuil d'un refus est-il décidé ou provisoire ? »
- Answer: « Oui, décidé »
- Interpretation: a cash-on-delivery order refused without a reason, or whose buyer is absent, is cancelled by the admin; the items go back to the sellers; the buyer owes nothing; the courier's trip is settled outside the application. From the first refusal or absence, the buyer can no longer pay cash on delivery. Decided threshold. Recognising the buyer depends on topic 3 (buyer account); whether the restriction can be lifted: OQ5.
- Update after the final review (stale reference, interpretation above unchanged): the buyer is recognised by her phone number (D104); the restriction can be lifted by the admin, case by case (D108, resolving OQ5).

**D39** — Source: Human (Q39). [HUMAIN] Topic 2 (V1 scope); recorded here so the numbering stays stable.
- Question (Q39): « Quels moyens de paiement la V1 propose-t-elle ? »
- Answer: « A,B,E »
- Chosen option (A): « Wave. »
- Chosen option (B): « Orange Money. »
- Chosen option (E): « Paiement à la livraison, en espèces. »
- Options not chosen: (C) « Carte bancaire. Le choix du prestataire est technique ; le build plan cite Stripe. », (D) « Virement bancaire. Si tu le gardes, OQ2 (comment on rembourse un virement) devra être posée. Sinon, le virement passe hors périmètre (H1). », (F) « Autre (précise lequel). »
- Interpretation: V1 offers three payment methods: Wave, Orange Money and cash on delivery. Bank card and bank transfer are not V1 payment methods (H9, and H1, confirmed out of scope by D39).

**D40** — Source: Human (Q40). [HUMAIN] Resolves OQ8; completes D37.
- Question (Q40): « Une commande payée en ligne est refusée sans motif à la livraison : qui garde le prix payé, et que deviennent les articles ? »
- Answer: « Dans ce cas le produit ne revient pas, le livreur laisse le produit là-bas que l'acheteuse le veuille ou non »
- Question (Q40, follow-up): « Les articles laissés malgré le refus comptent-ils comme une livraison normale ? »
- Answer: « A. Livraison normale »
- Chosen option (A): « Oui, livraison normale. L'admin enregistre la livraison. Le délai de retour de 24 h s'applique (D18), puis le prix entre dans le dû de la vendeuse (D3). L'acheteuse peut encore demander un retour pour un motif de défaut (D4) dans ce délai. »
- Interpretation: when an order paid online is refused without a reason, the courier leaves the items with the buyer anyway; they do not go back to the sellers. This counts as a normal delivery recorded by the admin: the 24 h return window applies (D18, D32), the buyer may still request a return for a D4 reason within it, then the price enters the seller's amount due (D3).

**D41** — Source: Human (Q41). [HUMAIN] Resolves OQ9.
- Question (Q41): « Une commande est payée en ligne, et l'acheteuse est absente à la livraison : quelle règle s'applique ? »
- Answer: « A. »
- Chosen option (A): « Annulation par l'admin. La commande est annulée (D33), et l'acheteuse est remboursée du prix des articles seulement (D34, D35). Les articles retournent chez les vendeuses. »
- Interpretation: an order paid online whose buyer is absent at delivery is cancelled by the admin; the buyer is refunded the items' price only, never the delivery fees; the items go back to their sellers.

### Topic 2 — Real V1 scope

D39 (V1 payment methods) is recorded above, in its numbering slot.

**D42** — Source: Human (Q42).
- Question (Q42): « Les trois moyens de paiement retenus (Wave, Orange Money, paiement à la livraison) sont-ils tous disponibles dès l'ouverture du site, ou certains arrivent-ils plus tard dans la V1 ? »
- Answer: « A. Les trois »
- Chosen option (A): « Les trois dès l'ouverture. »
- Interpretation: Wave, Orange Money and cash on delivery are all available when the site opens; none is phased in later.

**D43** — Source: Human (Q43).
- Question (Q43): « Par quels canaux l'application envoie-t-elle elle-même des notifications en V1 ? »
- Answer: « A, B et C »
- Chosen option (A): « WhatsApp. »
- Chosen option (B): « SMS. »
- Chosen option (C): « Email. »
- Context given with the question: « Une notification, ici, est un message que l'application envoie toute seule, par exemple « commande reçue » ou « commande livrée ». Un message que l'admin écrit à la main n'en est pas une. »
- Interpretation: in V1 the application itself sends automatic notifications through WhatsApp, SMS and email. Recipients, events and which channel serves which recipient/event are asked next.
- Update after the final review (stale reference, interpretation above unchanged): recipients, events and channels are decided in D44 and D90–D97.

**D44** — Source: Human (Q44).
- Question (Q44): « Qui reçoit des notifications de l'application en V1 ? »
- Answer: « A, B, C »
- Chosen option (A): « L'acheteuse. »
- Chosen option (B): « Le vendeur ou la vendeuse dont un article est concerné. »
- Chosen option (C): « L'admin (toi, ou le gérant). »
- Interpretation: the buyer, the seller whose item is concerned, and the admin all receive notifications. Which events notify whom, and through which channel: OQ10, asked after the order statuses (topic 3).
- Update after the final review (stale reference, interpretation above unchanged): OQ10 is resolved by D90–D97.

**D45** — Source: Human (Q45).
- Question (Q45): « En V1, les acheteuses peuvent-elles noter et commenter les produits, de façon visible par tous ? »
- Answer: « A »
- Chosen option (A): « Oui : une note de 1 à 5 et un commentaire facultatif, visibles par tous sur la fiche produit. »
- Interpretation: in V1 a review is a rating from 1 to 5 with an optional comment, public on the product page. Who may leave a review ("verifiable") and moderation: topic 3.
- Update after the final review (stale reference, interpretation above unchanged): who may review and moderation are decided in D109–D113.

**D46** — Source: Human (Q46).
- Question (Q46): « Quelles statistiques l'application montre-t-elle en V1 ? »
- Answer: « A,B,C »
- Chosen option (A): « Les ventes : nombre d'articles vendus et montant, par produit, par vendeur ou vendeuse, et par période. »
- Chosen option (B): « Les clics sur le bouton WhatsApp des fiches produit. »
- Chosen option (C): « La provenance des commandes : TikTok, WhatsApp, accès direct au site ou autre. »
- Options not chosen: (D) « Les visites des fiches produit. », (E) « Aucune statistique en V1. »
- Interpretation: V1 statistics are sales (items sold and amount, by product, seller and period), clicks on the product page WhatsApp button, and order source (TikTok, WhatsApp, direct, other). Product page visits are not counted (H10). When an item counts as "sold" for statistics is not yet defined.
- Update after the final review (stale reference, interpretation above unchanged): defined by D83: at the same moment as for the amount due (D3).

**D47** — Source: Human (Q47).
- Question (Q47): « Qui voit les statistiques ? »
- Answer: « B »
- Chosen option (B): « L'admin voit tout. Chaque vendeur ou vendeuse voit seulement les ventes de ses propres produits. »
- Interpretation: the admin sees all statistics for all products; each seller sees only the sales statistics of her own products, not WhatsApp clicks nor order source.

**D48** — Source: Human (Q48).
- Question (Q48): « En V1, l'application est-elle proposée en anglais en plus du français ? »
- Answer: « C »
- Chosen option (C): « Non : la V1 est en français seulement. »
- Interpretation: V1 is French only, for every audience (public site, seller space, back-office). English is out of scope (H11).

**D49** — Source: Human (Q49).
- Question (Q49): « Comment une acheteuse trouve-t-elle un produit sur le site en V1 ? »
- Answer: « B »
- Chosen option (B): « Par une recherche par mots-clés et des filtres (catégorie, prix, vendeur ou vendeuse, disponibilité), en plus de la navigation par catégories. »
- Interpretation: buyers find products through category browsing, keyword search, and filters on category, price, seller and availability.

**D50** — Source: Human (Q50).
- Question (Q50): « Comment les catégories sont-elles organisées ? »
- Answer: « B »
- Chosen option (B): « Chaque produit est dans une seule catégorie. Les catégories peuvent avoir des sous-catégories (ex. Mode › Chaussures). »
- Interpretation: each product belongs to exactly one category; categories can have subcategories. Maximum depth, and whether a product may sit in a parent category that has subcategories, are not yet decided.
- Update after the final review (stale reference, interpretation above unchanged): decided by D52.

**D51** — Source: Human (Q51).
- Question (Q51): « Qui crée, renomme et supprime les catégories ? »
- Answer: « A. L'admin seul »
- Chosen option (A): « L'admin seul. »
- Interpretation: only the admin creates, renames and deletes categories; sellers cannot propose one.

**D52** — Source: Human (Q52).
- Question (Q52): « Combien de niveaux les catégories peuvent-elles avoir, et un produit peut-il être rangé dans une catégorie qui a des sous-catégories ? »
- Answer: « A »
- Chosen option (A): « Deux niveaux au plus (catégorie › sous-catégorie). Un produit est toujours rangé au niveau le plus bas : dans une sous-catégorie s'il en existe, sinon dans la catégorie. »
- Interpretation: at most two levels (category › subcategory). A product always sits at the lowest level: in a subcategory when its category has any, otherwise in the category itself. What happens to products when the admin adds a subcategory to a category that already holds products, or deletes a category that holds products, is an edge case to ask later (OQ11).
- Update after the final review (stale reference, interpretation above unchanged): OQ11 is resolved by D134 and D135.

**D53** — Source: Human (Q53).
- Question (Q53): « En V1, un produit peut-il exister en plusieurs variantes (par exemple plusieurs tailles ou plusieurs couleurs) ? »
- Answer: « C. »
- Chosen option (C): « Oui, selon des caractéristiques que le vendeur ou la vendeuse nomme librement. »
- Interpretation: a product can have variants, defined by attributes the seller names freely (not a fixed list). Price and stock per variant, number of attributes per product, and buyer personalisation are asked next.
- Update after the final review (stale reference, interpretation above unchanged): decided by D54, D55 and D56.

**D54** — Source: Human (Q54).
- Question (Q54): « Chaque variante d'un produit a-t-elle son propre prix et son propre stock ? »
- Answer: « B »
- Chosen option (B): « Même prix pour toutes les variantes, mais un stock propre à chacune. »
- Interpretation: all variants of a product share the product's price; each variant has its own stock.

**D55** — Source: Human (Q55).
- Question (Q55): « Un produit peut-il combiner plusieurs caractéristiques à la fois, par exemple une taille et une couleur ? »
- Answer: « A »
- Chosen option (A): « Non, une seule caractéristique par produit. Exemple : la taille seulement, avec S, M et L. »
- Interpretation: a product has at most one variant attribute (freely named, D53); each of its values is a variant with its own stock (D54). No combinations of attributes.

**D56** — Source: Human (Q56).
- Question (Q56): « En V1, une acheteuse peut-elle personnaliser un article quand elle commande, par exemple avec un prénom brodé, une gravure ou une mesure ? »
- Answer: « A »
- Chosen option (A): « Non, pas de personnalisation en V1. »
- Interpretation: no buyer personalisation in V1 (H12).

**D57** — Source: Human (Q57).
- Question (Q57): « En V1, les vendeurs et vendeuses ont-ils leur propre accès à l'application ? »
- Answer: « A »
- Chosen option (A): « Oui. Chacun a un compte personnel pour gérer ses produits, voir ses commandes et voir ses ventes (D47). »
- Interpretation: every seller has a personal account to manage her products, see her orders and see her sales statistics. What she may do alone vs. under admin validation: topic 3.
- Update after the final review (stale reference, interpretation above unchanged): decided by D66–D72.

**D58** — Source: Human (Q58).
- Question (Q58): « Que voit un vendeur ou une vendeuse d'une commande qui contient ses articles ? »
- Answer: « C »
- Chosen option (C): « Comme A, plus le nom, le téléphone et l'adresse de l'acheteuse. »
- Option A, referenced by C: « Seulement ses propres articles (produit, variante, quantité) et l'état de la commande, sans aucune information sur l'acheteuse. »
- Interpretation: a seller sees, for each order containing her items, only her own items (product, variant, quantity), the order's state, and the buyer's name, phone number and address. She does not see other sellers' items. This gives sellers access to buyers' personal data: to keep in view for the personal-data topic (topic 3).
- Update after the final review (stale reference, interpretation above unchanged): duration of access decided by D118, limited by customer deactivation (D123).

**D59** — Source: Human (Q59). Resolves OQ3.
- Question (Q59): « Qui voit le dû et le solde d'un vendeur ou d'une vendeuse (D2) ? »
- Answer: « B »
- Chosen option (B): « L'admin, et chaque vendeur ou vendeuse pour son propre dû et son propre solde. »
- Option not chosen: (C) « Comme B, et le vendeur ou la vendeuse voit aussi le détail des reversements enregistrés (montant, date, moyen). »
- Interpretation: the admin sees every seller's amount due and balance; each seller sees her own amount due and balance, but not the detail of recorded payouts.

**D60** — Source: Human (Q60).
- Question (Q60): « Comment l'application sait-elle d'où vient une commande (TikTok, WhatsApp, accès direct, autre) pour la statistique de provenance (D46) ? »
- Answer: « A »
- Chosen option (A): « Automatiquement : les liens partagés sur TikTok ou WhatsApp portent une marque de provenance, et une commande passée sans lien marqué compte comme « accès direct ». »
- Interpretation: order source is detected automatically from a source marker carried by the links shared on TikTok or WhatsApp; an order placed without a marked link counts as "direct". The buyer is not asked. Source of an order taken through WhatsApp (topic 3) to confirm then.
- Update after the final review (stale reference, interpretation above unchanged): confirmed by D89: a WhatsApp order always has the source "WhatsApp".

### Topic 3a — Stock, validation, order statuses, WhatsApp orders, notifications

Documents read before this part: `docs/handoff/2026-12-05-0001-foundation-grilling-topic-2.md`, this report (whole), and the stock / validation / status / WhatsApp passages of `docs/inputs/japandina-build-plan-v1.0.md` (starting point only). `GLOSSARY.md`, `docs/adr/` and accepted specs still do not exist.

#### Stock

**D61** — Source: Human (Q61).
- Question (Q61): « À quel moment le stock d'une variante baisse-t-il quand une acheteuse commande ? »
- Answer: « C »
- Chosen option (C): « Seulement quand le paiement en ligne est confirmé. En paiement à la livraison, le stock baisse dès la commande. Tant que le paiement en ligne n'est pas confirmé, une autre acheteuse peut prendre le même article. »
- Options not chosen: (A) « Dès que la commande est passée, quel que soit le moyen de paiement. », (B) « Dès que la commande est passée, mais pour un temps limité si le paiement est en ligne. L'article est mis de côté en attendant le paiement. Si le paiement n'est pas confirmé dans ce délai, le stock revient. Le délai serait à fixer. En paiement à la livraison, le stock baisse dès la commande. », (D) « Quand l'admin confirme la commande, quel que soit le moyen de paiement. », (E) « À la livraison enregistrée. Jusque-là, plusieurs commandes peuvent viser le même dernier article. »
- Interpretation: a variant's stock decreases when an online payment (Wave, Orange Money) is confirmed, and as soon as a cash-on-delivery order is placed. No reservation during online payment.

**D62** — Source: Human (Q62).
- Question (Q62): « Que se passe-t-il quand un paiement en ligne est confirmé alors que le stock de la variante est déjà à 0 ? »
- Answer: « A »
- Chosen option (A): « Le paiement ne peut pas aboutir. Juste avant de valider le paiement, l'application revérifie le stock et bloque le paiement s'il est à 0. Il faudra vérifier que Wave et Orange Money permettent ce contrôle sans qu'il reste une petite fenêtre où deux paiements passent. »
- Interpretation: the stock is checked again right before the online payment is validated; the payment is blocked when the stock is 0. Feasibility with Wave and Orange Money: OQ16. Residual window: D63.

**D63** — Source: Human (Q63). [HUMAIN]
- Question (Q63): « Le contrôle de D62 pourrait ne pas fermer complètement la fenêtre : deux paiements lancés à la même seconde, ou un prestataire qui confirme en retard. Si un paiement est quand même pris pour un article dont le stock est à 0, que se passe-t-il ? »
- Answer: « A »
- Chosen option (A): « L'admin annule la commande pour rupture (D33). L'acheteuse est remboursée du prix des articles seulement, selon D34 et D35. »
- Interpretation: if a payment is still taken for an item whose stock is 0, the admin cancels the order as a stock-out; the buyer is refunded the items' price only, never the delivery fees.

**D64** — Source: Human (Q64).
- Question (Q64): « Quand une commande est annulée, le stock des articles revient-il ? »
- Answer: « B »
- Chosen option (B): « Oui, mais seulement quand l'admin enregistre que les articles sont revenus chez le vendeur ou la vendeuse. Si l'annulation arrive avant que le livreur ait récupéré les articles, le stock revient dès l'annulation. »
- Interpretation: on cancellation before pickup (D75), stock comes back immediately; after pickup, it comes back when the admin records that the items are back with their seller.
- Update after the cancellation review (interpretation above unchanged): after a cancellation en route (D163), the stock of an item that comes back returns only if the admin marks it resellable (D165); a lost item never comes back, so its stock does not return.

**D65** — Source: Human (Q65).
- Question (Q65): « Quand un retour est accepté et que l'admin enregistre que l'article est revenu chez son vendeur ou sa vendeuse (D30), le stock revient-il ? »
- Answer: « C »
- Chosen option (C): « L'admin indique pour chaque retour si l'article est revendable. Le stock revient seulement si la réponse est oui. »
- Interpretation: for each returned item, the admin records whether it is resellable; stock comes back only if it is.

#### Admin validation of seller changes

**D66** — Source: Human (Q66).
- Question (Q66): « Quand un vendeur ou une vendeuse crée un produit, devient-il visible des acheteuses tout de suite ? »
- Answer: « B »
- Chosen option (B): « Oui, tout de suite. L'admin peut le retirer ensuite. »
- Options not chosen: (A) « Non. Le produit reste invisible tant que l'admin ne l'a pas validé. L'admin peut aussi le refuser. », (C) « Oui, tout de suite, sans aucun contrôle de l'admin. »
- Interpretation: a product created by a seller is visible immediately; the admin can withdraw it afterwards. This departs from the build plan (« Un produit ne peut être publié sans validation admin »); the human's answer prevails. Meaning of "withdraw" and effect on orders in progress: OQ17.
- Update after the final review (stale reference, interpretation above unchanged): OQ17 is resolved by D136: withdrawing hides the product; the admin cancels the orders in progress that contain it.

**D67** — Source: Human (Q67). [HUMAIN]
- Question (Q67): « Quand un vendeur ou une vendeuse change le prix d'un produit déjà visible, quand le nouveau prix s'applique-t-il ? »
- Answer: « A »
- Chosen option (A): « Seulement une fois que l'admin l'a validé. D'ici là, l'ancien prix reste affiché et appliqué. »
- Interpretation: a seller's price change takes effect only after admin validation; until then the old price is shown and applied.

**D68** — Source: Human (Q68). [HUMAIN]
- Question (Q68): « Une acheteuse a mis un article dans son panier, ou a déjà passé commande, et le nouveau prix est validé entre-temps. Quel prix s'applique ? »
- Answer: « A »
- Chosen option (A): « Le prix est figé au moment où la commande est passée. Un changement validé après ne touche pas les commandes déjà passées. Un article encore dans le panier prend le nouveau prix, et l'acheteuse le voit avant de commander. »
- Interpretation: an order's prices are frozen when it is placed; a cart item takes the current validated price, shown before ordering.

**D69** — Source: Human (Q69).
- Question (Q69): « Quand un vendeur ou une vendeuse change le stock d'une variante, quand le changement s'applique-t-il ? »
- Answer: « E »
- Chosen option (E): « Selon le sens : une hausse s'applique tout de suite, une baisse attend la validation. »
- Interpretation: a seller's stock increase applies immediately; a decrease waits for admin validation. Does not cover automatic stock returns (D64, D65). Consequence noted with the human: until a decrease is validated, the old stock stays on sale, so an item the seller no longer has can be ordered; that ends in a stock-out cancellation (D33) and, if paid online, a refund of the items' price only (D35).
- Update after the critical review (interpretation above unchanged): the immediate stock increase is confirmed; orders beyond the real stock end in stock-out cancellations, an accepted risk (D157).

**D70** — Source: Human (Q70).
- Question (Q70): « Quand un vendeur ou une vendeuse modifie autre chose que le prix ou le stock d'un produit visible, quand la modification s'applique-t-elle ? Il peut s'agir du nom, de la description, des photos, de la catégorie, ou de l'ajout ou du retrait d'une variante. »
- Answer: « a »
- Chosen option (A): « Tout de suite. L'admin peut revenir dessus ensuite, comme pour la création (D66). »
- Interpretation: any change other than price or stock (name, description, photos, category, adding or removing a variant) applies immediately; the admin can undo it afterwards.

**D71** — Source: Human (Q71). Workaround accepted.
- Question (Q71): « Pour le premier contournement (recréer un produit pour changer son prix sans validation), que décides-tu ? »
- Context given with the question: « Un changement de prix attend la validation (D67), mais la création d'un produit est visible tout de suite (D66). Un vendeur ou une vendeuse peut donc recréer le même produit à un autre prix, et ce prix s'applique sans validation. »
- Answer: « A »
- Chosen option (A): « On l'accepte tel quel. L'admin peut retirer le doublon après coup (D66). »
- Interpretation: recreating a product to bypass price validation is an accepted workaround; the admin's remedy is to withdraw the duplicate afterwards.

**D72** — Source: Human (Q72). Workaround accepted.
- Question (Q72): « Pour le second contournement (retirer une variante revient à mettre son stock à 0 sans validation), que décides-tu ? »
- Answer: « A »
- Chosen option (A): « On l'accepte tel quel. Retirer une variante s'applique tout de suite, même si cela fait baisser le stock sans validation. »
- Interpretation: removing a variant applies immediately even though it lowers stock without validation. Effect on orders in progress containing that variant: OQ17.
- Update after the final review (stale reference, interpretation above unchanged): OQ17 is resolved by D137: the variant is hidden; the admin cancels the orders in progress that contain it.

#### Order statuses and transitions

**D73** — Source: Human (Q73).
- Question (Q73): « Une fois la commande passée (et le paiement confirmé s'il est en ligne), l'admin doit-il la confirmer avant qu'elle avance vers la livraison ? »
- Answer: « B »
- Chosen option (B): « Oui, mais seulement pour le paiement à la livraison. Une commande payée en ligne avance directement. »
- Interpretation: a cash-on-delivery order must be confirmed by the admin before it moves on; an order paid online moves on directly. An unreachable buyer is already a cancellation reason (D33).

**D74** — Source: Human (Q74).
- Question (Q74): « Entre la commande confirmée (ou payée) et le départ du livreur, le vendeur ou la vendeuse fait-il quelque chose dans l'application ? »
- Answer: « B »
- Chosen option (B): « Non. L'admin coordonne avec les vendeurs et vendeuses hors de l'application, puis enregistre lui-même que les articles sont prêts. »
- Interpretation: sellers take no action in the application for preparation; the admin coordinates outside it and records that the items are ready.
- Update after the critical review (interpretation above unchanged): a partly ready multi-seller order is waited for or cancelled whole (D158c).

**D75** — Source: Human (Q75).
- Question (Q75): « L'admin enregistre-t-il le moment où le livreur a récupéré les articles, c'est-à-dire le départ en livraison ? »
- Answer: « A »
- Chosen option (A): « Oui. L'admin enregistre que le livreur a récupéré les articles, et la commande passe « en livraison ». »
- Interpretation: the admin records the pickup by the courier; the order becomes "out for delivery". This is the point D64 uses to decide when stock comes back.

**D76** — Source: Human (Q76).
- Question (Q76): « L'admin enregistre-t-il dans la commande qui est le livreur choisi (D15) ? »
- Answer: « C »
- Chosen option (C): « Non. Le livreur n'apparaît pas dans l'application. »
- Interpretation: the courier's identity is not stored in the application (H15).

**D77** — Source: Human (Q77).
- Question (Q77): « Une acheteuse choisit Wave ou Orange Money, mais le paiement n'aboutit pas : elle abandonne, le paiement échoue, ou il est bloqué parce que le stock est à 0 (D62). Ce qu'elle a commencé est-il une commande ? »
- Answer: « A »
- Chosen option (A): « Non. Ce n'est une commande qu'une fois le paiement confirmé. Avant, ni l'admin ni les vendeurs et vendeuses n'en voient rien. »
- Interpretation: an online-payment order exists only once its payment is confirmed; failed or abandoned attempts are not orders and are invisible to the admin and sellers.

**D78** — Source: Human (Q78).
- Question (Q78): « Après « Livrée », une commande a-t-elle un statut final ? »
- Answer: « C »
- Chosen option (C): « Non. « Livrée » est le dernier statut. Les retours et l'arrivée des espèces sont suivis à part. »
- Options not chosen: (A) « Oui, « Terminée ». La commande y passe automatiquement quand trois conditions sont réunies : le délai de retour de 24 h est écoulé, aucune demande de retour n'est en cours, et le paiement est reçu. », (B) « Oui, « Terminée », mais c'est l'admin qui l'y fait passer à la main. »
- Interpretation: "Delivered" is the last order status. Returns (per item) and cash receipt (D21) are tracked separately from the order status.

**D79** — Source: Human (Q79).
- Question (Q79): « Comment l'acheteuse fait-elle sa demande de retour (D4), dans les 24 h qui suivent la livraison ? »
- Answer: « A et B »
- Chosen option (A): « Dans l'application, depuis sa commande. Cela suppose qu'elle puisse retrouver sa commande, ce qui touche au compte acheteuse (sujet à venir). »
- Chosen option (B): « Hors de l'application (WhatsApp, appel). L'admin enregistre la demande. Il faudra alors savoir quelle heure compte pour le délai : celle où l'acheteuse a écrit, ou celle de l'enregistrement. »
- Interpretation: a buyer can request a return either in the application from her order, or outside it (WhatsApp, call), in which case the admin records it.

**D80** — Source: Human (Q80).
- Question (Q80): « Quand la demande de retour arrive hors de l'application et que l'admin l'enregistre, quelle heure compte pour le délai de 24 h ? »
- Answer: « A · heure de demande »
- Chosen option (A): « L'heure où l'acheteuse a fait sa demande. L'admin la saisit au moment d'enregistrer, même si les 24 h sont passées entre-temps. »
- Interpretation: for a request made outside the application, the time the buyer made it counts; the admin enters it when recording. Consequence noted with the human: a late-recorded but timely request may concern an item already in the amount due, or already paid out; if the return is accepted, the amount due is corrected and the balance may go negative (D26).

**D81** — Source: Human (Q81).
- Question (Q81): « Le délai de restitution de 24 h (D31) est écoulé et l'admin n'a pas enregistré que l'article est revenu chez son vendeur ou sa vendeuse. Qui fait passer le retour à « annulé » ? »
- Answer: « A · automatique »
- Chosen option (A): « L'application, automatiquement, à la fin des 24 h. »
- Interpretation: the application cancels the return automatically when the 24 h restitution window ends without a recorded hand-back.

**D82** — Source: Human (Q82). [HUMAIN]
- Question (Q82): « Le même décalage qu'en Q80 peut se produire à la restitution. L'acheteuse rend l'article dans les 24 h, mais le vendeur ou la vendeuse ne prévient l'admin qu'après. L'annulation automatique (D81) est alors déjà passée. Que se passe-t-il ? »
- Answer: « A »
- Chosen option (A): « L'admin enregistre l'heure réelle de la remise. Si elle tombe dans le délai, l'annulation automatique est défaite et le retour reprend son cours (remboursement, D29). »
- Interpretation: the admin records the actual hand-back time; if it falls within the window, the automatic cancellation is undone and the return proceeds to refund.
- Update after the critical review (interpretation above unchanged): if the item had already entered the amount due, it is corrected as in D80, the balance possibly negative (D158b).

**D83** — Source: Human (Q83).
- Question (Q83): « Pour les statistiques de ventes (D46), à quel moment un article compte-t-il comme « vendu » ? »
- Answer: « C »
- Chosen option (C): « Au même moment que pour le dû (D3) : livré, payé, et délai de retour écoulé. »
- Interpretation: an item counts as sold in statistics at the same moment it enters the amount due (D3, with D19 when a return request is pending).

#### Orders through WhatsApp

**D84** — Source: Human (Q84).
- Question (Q84): « Sur une fiche produit, à qui le bouton WhatsApp prérempli envoie-t-il l'acheteuse ? »
- Answer: « A · Japandina »
- Chosen option (A): « Au numéro WhatsApp de Japandina, tenu par l'admin. »
- Interpretation: the prefilled WhatsApp button reaches Japandina's number, handled by the admin, never a seller's number.

**D85** — Source: Human (Q85).
- Question (Q85): « Quand une acheteuse se met d'accord sur WhatsApp avec l'admin pour acheter un article, cela devient-il une commande dans l'application ? »
- Answer: « A »
- Chosen option (A): « Oui. L'admin saisit la commande dans l'application pour l'acheteuse, et elle suit les mêmes règles : stock, statuts, dû, retours. »
- Interpretation: an order agreed on WhatsApp is entered by the admin in the application on the buyer's behalf and follows the same rules as any order.

**D86** — Source: Human (Q86). [HUMAIN]
- Question (Q86): « Pour une commande que l'admin saisit après un échange WhatsApp (D85), comment l'acheteuse paie-t-elle ? »
- Answer: « Option A »
- Chosen option (A): « Seulement à la livraison, en espèces. »
- Interpretation: an order entered by the admin after a WhatsApp exchange is always cash on delivery (H14).

**D87** — Source: Human (Q87).
- Question (Q87): « Une commande saisie par l'admin après un échange WhatsApp passe-t-elle par l'étape « À confirmer » (D73) ? »
- Answer: « A »
- Chosen option (A): « Non. Elle est créée directement « Confirmée », car l'échange WhatsApp tient lieu de confirmation. »
- Interpretation: a WhatsApp order is created directly as confirmed; the WhatsApp exchange is the confirmation.

**D88** — Source: Human (Q88).
- Question (Q88): « Une acheteuse restreinte (D38, plus de paiement à la livraison) écrit sur WhatsApp. Les commandes saisies par l'admin se paient seulement à la livraison (D86). Que se passe-t-il ? »
- Answer: « A »
- Chosen option (A): « L'admin ne peut pas saisir sa commande, et il la renvoie vers le site pour payer en ligne. »
- Interpretation: a restricted buyer cannot have a WhatsApp order entered for her; the admin directs her to the site to pay online. Recognising the buyer depends on the buyer-account topic.
- Update after the final review (stale reference, interpretation above unchanged): the buyer is recognised by her phone number (D104).

**D89** — Source: Human (Q89). Confirms D60 for WhatsApp orders.
- Question (Q89): « Quelle provenance (D46, D60) porte une commande saisie par l'admin après un échange WhatsApp ? »
- Answer: « A · Toujours WhatsApp »
- Chosen option (A): « Toujours « WhatsApp ». »
- Interpretation: an order entered by the admin after a WhatsApp exchange always has the source "WhatsApp".

#### Notifications (resolves OQ10)

**D90** — Source: Human (Q90), completed by D91.
- Question (Q90): « Parmi ces événements, lesquels déclenchent une notification automatique **à l'acheteuse** ? Plusieurs choix sont possibles. »
- Answer: « A, B, F, G et L »
- Chosen option (A): « Commande enregistrée : payée en ligne, ou passée en paiement à la livraison et donc à confirmer. »
- Chosen option (B): « Commande confirmée par l'admin (paiement à la livraison, D73). »
- Chosen option (F): « Commande annulée (D33, D38, D41). »
- Chosen option (G): « Demande de retour enregistrée (D79). »
- Chosen option (L): « Paiement à la livraison retiré après un refus ou une absence (D38). »
- Options not chosen: (C) « Commande prête (D74). », (D) « Commande en livraison (D75). », (E) « Commande livrée (D16). », (H) « Retour accepté, avec le rappel du délai de restitution de 24 h (D31), ou retour refusé. » (added by D91), (I) « Article rendu enregistré (D30). », (J) « Remboursement effectué (D7, D9). », (K) « Retour annulé faute de restitution (D81). »
- Interpretation: the buyer is notified when her order is recorded, confirmed (cash on delivery) or cancelled, when her return request is recorded, when her return is accepted or refused (D91), and when she loses cash on delivery.

**D91** — Source: Human (Q91). Adds option H of Q90.
- Question (Q91): « Comment l'acheteuse apprend-elle que son retour est accepté, et que le délai de 24 h pour rendre l'article a commencé ? »
- Answer: « C »
- Chosen option (C): « On ajoute H aux notifications de l'acheteuse : retour accepté, avec le rappel du délai, ou retour refusé. »
- Option H of Q90, referenced by C: « Retour accepté, avec le rappel du délai de restitution de 24 h (D31), ou retour refusé. »
- Interpretation: the buyer is notified when her return is accepted (with a reminder of the 24 h restitution window) or refused.

**D92** — Source: Human (Q92).
- Question (Q92): « Lesquels de ces événements déclenchent une notification automatique **au vendeur ou à la vendeuse** concerné ? Plusieurs choix sont possibles. »
- Answer: « A,B,C,D,E,F,G,K »
- Chosen option (A): « Nouvelle commande confirmée qui contient ses articles. »
- Chosen option (B): « Commande annulée qui contient ses articles. »
- Chosen option (C): « Commande en livraison : ses articles ont été récupérés. »
- Chosen option (D): « Commande livrée. »
- Chosen option (E): « Demande de retour sur un de ses articles. »
- Chosen option (F): « Retour accepté ou refusé. D5 dit déjà « La vendeuse est informée », sans préciser comment. »
- Chosen option (G): « Retour annulé faute de restitution (D81). »
- Chosen option (K): « Reversement enregistré (D2). »
- Options not chosen: (H) « Changement de prix validé ou refusé (D67). », (I) « Baisse de stock validée ou refusée (D69). », (J) « Produit retiré par l'admin, ou modification défaite par l'admin (D66, D70). »
- Interpretation: the seller is notified of confirmed and cancelled orders containing her items, their pickup and delivery, return requests, return decisions and automatic return cancellations on her items, and recorded payouts. She is not notified of validation outcomes nor of admin withdrawals or undoings. D5's "the seller is informed" is fulfilled by this notification.

**D93** — Source: Human (Q93).
- Question (Q93): « Lesquels de ces événements déclenchent une notification automatique **à l'admin** ? Plusieurs choix sont possibles. »
- Answer: « De A à I »
- Chosen option (A): « Nouvelle commande à confirmer, en paiement à la livraison (D73). »
- Chosen option (B): « Nouvelle commande payée en ligne (D77). »
- Chosen option (C): « Demande de retour faite par l'acheteuse dans l'application (D79). »
- Chosen option (D): « Changement de prix à valider (D67). »
- Chosen option (E): « Baisse de stock à valider (D69). »
- Chosen option (F): « Nouveau produit créé, visible tout de suite (D66). »
- Chosen option (G): « Produit modifié, avec un changement visible tout de suite (D70). »
- Chosen option (H): « Retour annulé automatiquement faute de restitution (D81). »
- Chosen option (I): « Paiement en ligne pris alors que le stock était à 0, avec une annulation à faire (D63). »
- Interpretation: the admin is notified of all nine events listed.

**D94** — Source: Human (Q94).
- Question (Q94): « Par quel canal l'acheteuse reçoit-elle ses notifications ? »
- Answer: « D »
- Chosen option (D): « WhatsApp, et un SMS si le message WhatsApp n'aboutit pas. »
- Interpretation: buyer notifications go by WhatsApp, with SMS as fallback when the WhatsApp message fails; email is a third fallback (D97).

**D95** — Source: Human (Q95).
- Question (Q95): « Par quel canal le vendeur ou la vendeuse reçoit-il ou elle ses notifications ? Précise ce que tu veux. »
- Note: first asked in a two-question dialog (against the one-question rule), where the human chose "Something else" without text; asked again alone.
- Answer: « WhatsApp puis SMS »
- Interpretation: seller notifications go by WhatsApp, with SMS as fallback; email is a third fallback (D97).

**D96** — Source: Human (Q96).
- Question (Q96): « Q96 — Par quel canal l'admin reçoit-il ses notifications ? »
- Answer: « B. WhatsApp puis SMS »
- Chosen option (B): « WhatsApp, et un SMS si le message WhatsApp n'aboutit pas. »
- Interpretation: admin notifications go by WhatsApp, with SMS as fallback; email is a third fallback (D97).

**D97** — Source: Human (Q97). Completes D43.
- Question (Q97): « Que devient l'email ? »
- Context given with the question: « D43 retient trois canaux : WhatsApp, SMS et email. Avec D94 à D96, aucun destinataire ne reçoit d'email. »
- Answer: « C. »
- Chosen option (C): « Il sert de troisième secours, après WhatsApp puis SMS. »
- Interpretation: for every recipient, a notification is sent by WhatsApp; if it fails, by SMS; if that fails too, by email. Requires an email address (buyer: OQ18).
- Update after the final review (stale reference, interpretation above unchanged): OQ18 is resolved by D107: the buyer's email is optional; without it, her notifications stop at SMS.

### Deduced — order statuses (names provisional)

Deduced from D16, D32, D33, D38, D41, D73–D78, D87; status names are working labels, not user-facing wording (not yet decided).

| Status | Entered when | By |
|---|---|---|
| To confirm (À confirmer) | Cash-on-delivery order placed on the site (D73) | the buyer |
| Confirmed (Confirmée) | Online payment confirmed (D77), admin confirmation (D73), or WhatsApp order entered (D87) | the system or the admin |
| Ready (Prête) | Admin records items ready at the sellers (D74) | the admin |
| Out for delivery (En livraison) | Admin records the courier's pickup (D75) | the admin |
| Delivered (Livrée) — last status (D78) | Admin records the delivery (D16, D32) | the admin |
| Cancelled (Annulée) | Before delivery (D33, D63, D136, D137), or on refusal/absence (D38, D41), or on a refusal at the door for a return reason in cash on delivery (D132) | the admin |
| Cancelled (Annulée), automatic | "To confirm" for 10 h since the order was placed (D98, D99) | the system |

Update after the cancellation review (table above unchanged): "Cancelled" is also entered after pickup, when the order does not reach the customer for a reason not coming from her (D163), by the admin.

Tracked apart from the order status (D78): cash receipt (D21), and per item return: Requested (D79, D80) → Accepted / Refused (D5) → Item handed back (D30, D82), with resellable yes/no (D65) → Refunded (D7, D9); or Accepted → Cancelled when not handed back in time (D31, D81, undone by D82).

### Topic 3b — Unconfirmed orders, buyer account, reviews, warranty, terms and personal data, sample data, edge cases

Documents read before this part: `docs/handoff/2026-12-05-0001-foundation-grilling-topic-3a.md`, this report (whole), and the reviews (§14) and warranty / electronics (§22) passages of `docs/inputs/japandina-build-plan-v1.0.md` (starting point only). `GLOSSARY.md`, `docs/adr/` and accepted specs still do not exist.

Numbering note: D100, D101, D103, D117, D120 and D121 are not used (Q100 and Q101 complete D99, Q103 clarifies D102, Q117 is deferred as R3, Q120 was withdrawn unanswered, Q121 completes D119). Kept so the `Dn` ↔ `Qn` match stays readable; never reused.

Topic 3c (last session): D139–D142 sit with the sample data below D128; D143–D150 are under "Actors" and "Glossary terms", after the edge cases. D138, D147 and D151 are not used (Q138 sets the reopening criterion of R3, Q147 clarifies D146, Q151 approves the glossary). Documents read before topic 3c: `docs/handoff/2026-12-05-0001-foundation-grilling-topic-3a.md` and this report (whole); `GLOSSARY.md`, `docs/adr/` and accepted specs did not exist yet.

#### Unconfirmed cash-on-delivery order

**D98** — Source: Human (Q98).
- Question (Q98): « Une commande en paiement à la livraison reste « À confirmer » (D73). Le stock a déjà baissé dès la commande (D61). Que se passe-t-il si l'admin ne la confirme pas et ne l'annule pas ? »
- Answer: « A »
- Chosen option (A): « Elle est annulée automatiquement après un délai, à fixer. Le stock revient (D64) et l'acheteuse est notifiée (D90). Cela ferait une exception à D33, selon laquelle seul l'admin annule. »
- Interpretation: a cash-on-delivery order still "to confirm" after the delay of D99 is cancelled automatically by the application; its stock comes back (before pickup, D64) and the buyer is notified (D90, option F). Explicit exception to D33 (only the admin cancels).
- Update after the critical review (interpretation above unchanged): it triggers the "order cancelled" notifications to the customer and the sellers (D160).

**D99** — Source: Human (Q99, revised during Q100; completed by Q101).
- Question (Q99): « Au bout de combien de temps une commande restée « À confirmer » est-elle annulée automatiquement, et cette durée est-elle décidée ou provisoire ? »
- First answer, replaced: « 6h, décidée. »
- Question (Q100): « Comment se comptent ces 6 h ? Exemple : une commande passée à 23 h serait annulée à 5 h du matin si la nuit compte. »
- Answer (revised): « Bon on va plutôt dire 10h à partir du moment où la commande est passée »
- Question (Q101): « Je confirme deux points sur ces 10 h, pour ne rien supposer : 1. La nuit compte-t-elle ? Une commande passée à 23 h serait alors annulée à 9 h. 2. Cette durée de 10 h est-elle décidée, comme les 6 h, ou provisoire ? »
- Answer (point 1): « Oui, nuit comprise »
- Question (Q101, point 2 asked again): « Il me manque le second point : la durée de 10 h est-elle **décidée** ou **provisoire** ? »
- Answer (point 2): « Décidée »
- Interpretation: the automatic cancellation of D98 happens 10 hours after the order was placed, night included. Decided value.

#### Buyer account

**D102** — Source: Human (Q102, clarified by Q103).
- Question (Q102): « Une acheteuse doit-elle avoir un compte pour commander sur le site ? »
- Answer: « Elle peut commander sans compte »
- Clarification question (Q103): « Une acheteuse peut-elle aussi créer un compte si elle le souhaite ? »
- Answer: « B. Compte facultatif »
- Chosen option (B of Q103): « Oui. Le compte est facultatif : on peut commander avec ou sans. »
- Interpretation: a buyer account exists and is optional; a buyer can order with or without one.

**D104** — Source: Human (Q104).
- Question (Q104): « Comment l'application reconnaît-elle une acheteuse, avec ou sans compte ? C'est nécessaire, par exemple, pour appliquer la restriction du paiement à la livraison (D38, D88). »
- Answer: « A. »
- Chosen option (A): « Par son numéro de téléphone. Toutes les commandes passées avec le même numéro sont celles de la même acheteuse, qu'elle ait un compte ou non. Une acheteuse restreinte peut contourner la restriction en utilisant un autre numéro. »
- Interpretation: a buyer is identified by her phone number; all orders with the same number belong to the same buyer, with or without account. Accepted workaround: a restricted buyer can use another number.

**D105** — Source: Human (Q105).
- Question (Q105): « Une acheteuse **sans compte** peut-elle retrouver sa commande dans l'application, pour la suivre ou pour demander un retour (D79) ? »
- Answer: « A. Oui »
- Chosen option (A): « Oui. Elle retrouve sa commande sans compte et peut y demander un retour. Le moyen de vérifier que c'est bien elle (lien personnel, code reçu sur son téléphone…) sera choisi par `/architect`. »
- Interpretation: a buyer without account can find her order in the application, follow it and request a return from it. How she proves it is hers: OQ20.

**D106** — Source: Human (Q106).
- Question (Q106): « Qu'apporte un compte à une acheteuse, par rapport à une commande sans compte ? Plusieurs choix sont possibles. »
- Answer: « A,B,C »
- Chosen option (A): « L'historique de toutes ses commandes au même endroit. »
- Chosen option (B): « Ses coordonnées et son adresse sont enregistrées, ce qui évite de les ressaisir. »
- Chosen option (C): « Une condition pour laisser un avis. Ce point peut aussi être tranché avec les avis. »
- Interpretation: an account gives the history of all her orders, saved contact details and address, and is required to leave a review.

**D107** — Source: Human (Q107). Resolves OQ18.
- Question (Q107): « L'adresse email de l'acheteuse est-elle demandée ? C'est le dernier secours des notifications (D97, OQ18). Le téléphone, lui, est demandé dans tous les cas (D58, D104). »
- Answer: « B. »
- Chosen option (B): « Elle est facultative, avec ou sans compte. Sans email, les notifications s'arrêtent au SMS. »
- Interpretation: the buyer's email is optional, with or without account; without one, her notifications stop at SMS. Her phone number is always required.

**D108** — Source: Human (Q108). Resolves OQ5.
- Question (Q108): « La restriction du paiement à la livraison (D38) peut-elle être levée, et par qui ? C'est OQ5. »
- Answer: « B »
- Chosen option (B): « L'admin peut la lever à la main, au cas par cas. »
- Interpretation: only the admin can lift a buyer's cash-on-delivery restriction, manually, case by case.

#### Reviews

**D109** — Source: Human (Q109). Completes D45.
- Question (Q109): « Qui peut laisser un avis sur un produit ? »
- Answer: « A »
- Chosen option (A): « Une acheteuse dont l'article de ce produit compte comme vendu (D83) : livré, payé, et délai de retour écoulé. »
- Interpretation: a buyer may review a product only once an item of it she bought counts as sold (delivered, paid, return window elapsed), and only with an account (D106).

**D110** — Source: Human (Q110).
- Question (Q110): « Une acheteuse a acheté sans compte, ou par WhatsApp (D85). Elle crée ensuite un compte avec le même numéro. Ces achats lui permettent-ils de laisser un avis ? »
- Answer: « A · Tout achat »
- Chosen option (A): « Oui. Tout achat lié à son numéro (D104) compte, qu'il ait été fait avec un compte, sans compte ou par WhatsApp. »
- Interpretation: every purchase linked to her phone number opens the right to review, whatever the ordering channel. Verifying that the account holder owns the number: OQ21.

**D111** — Source: Human (Q111).
- Question (Q111): « Combien d'avis une acheteuse peut-elle laisser sur un même produit, et peut-elle les modifier ? »
- Answer: « A »
- Chosen option (A): « Un avis par acheteuse et par produit, qu'elle peut modifier ou supprimer. »
- Interpretation: one review per buyer per product; she can edit or delete it.

**D112** — Source: Human (Q112).
- Question (Q112): « Quand un avis devient-il visible de tous, et l'admin peut-il intervenir ? »
- Answer: « A »
- Chosen option (A): « Il est visible tout de suite, et l'admin peut le masquer ensuite. »
- Interpretation: a review is public immediately; the admin can hide it afterwards (moderation after publication).

**D113** — Source: Human (Q113).
- Question (Q113): « Que peut faire le vendeur ou la vendeuse face aux avis sur ses produits ? Plusieurs choix sont possibles. »
- Answer: « A »
- Chosen option (A): « Rien, à part les lire. »
- Options not chosen: (B) « Répondre publiquement à un avis. », (C) « Signaler un avis à l'admin, qui décide de le masquer ou non (D112). »
- Interpretation: a seller can only read the reviews on her products; no public reply, no flagging in the application (H18).

**D114** — Source: Human (Q114). Adds an event to D92 and D93.
- Question (Q114): « Un nouvel avis déclenche-t-il une notification automatique (D93, D92) ? »
- Answer: « C »
- Chosen option (C): « Oui, aux deux. »
- Options of Q114 referenced by C: (A) « Oui, à l'admin seulement. », (B) « Oui, au vendeur ou à la vendeuse seulement. »
- Interpretation: a new review notifies both the admin and the seller of the product, through the channels of D95–D97.

#### Warranty

**D115** — Source: Human (Q115).
- Question (Q115): « En V1, existe-t-il une garantie au-delà de ce retour de 24 h ? »
- Answer: « A »
- Chosen option (A): « Non. Passé 24 h, l'application n'offre aucun recours, et tout se règle hors de l'application. »
- Interpretation: no warranty in the application in V1, for any product including electronics; past the 24 h return window, everything is settled outside the application (H17).

#### Terms of sale and personal data

**D116** — Source: Human (Q116). [HUMAIN] (legal impact)
- Question (Q116): « Comment l'acheteuse accepte-t-elle les conditions générales de vente (CGV) ? »
- Context given with the question: « Le contenu juridique ne sera pas inventé : il viendra de toi, ou d'un conseil que tu choisiras. »
- Answer: « A »
- Chosen option (A): « Elle doit cocher une case « j'accepte les CGV » avant chaque commande. L'application garde la trace de cette acceptation et de la version des CGV acceptée. »
- Interpretation: before each order on the site, the buyer must tick an acceptance box; the application records the acceptance and the accepted terms version. The terms' text comes from the human. WhatsApp orders: R3.

**D118** — Source: Human (Q118). Completes D58; limited by D123.
- Question (Q118): « Un vendeur ou une vendeuse voit le nom, le téléphone et l'adresse de l'acheteuse (D58). Pendant combien de temps ? »
- Answer: « A »
- Chosen option (A): « Toujours, pour toutes ses commandes, même anciennes. »
- Interpretation: a seller keeps seeing the buyer's name, phone and address for all her orders, including old ones, unless the buyer is deactivated (D123).

**D119** — Source: Human (Q119, revised; completed by Q121). [HUMAIN] (legal impact)
- Question (Q119): « Une acheteuse peut-elle faire supprimer ses données personnelles (compte, coordonnées) ? Le cadre légal applicable au Sénégal reste à vérifier de ton côté. Ici, je ne demande que ce que fait l'application. »
- First answer, replaced: « B. »
- First chosen option (B), replaced: « Oui, elle supprime elle-même son compte dans l'application, avec le même effet sur les commandes. »
- Question Q120, withdrawn unanswered after the revision: « Quand une acheteuse supprime son compte (D119), que devient une restriction du paiement à la livraison sur son numéro ? »
- Answer (revised): « Je reviens sur Q119, une acheteuse ne peut pas supprimer son compte sur la v1 »
- Clarification question (Q121): « Une acheteuse peut-elle, en V1, faire supprimer ses données d'une autre façon ? »
- Answer: « Seul l'admin peut le faire »
- Option of Q119 this answer matches (A): « Oui, sur demande à l'admin hors de l'application. L'admin la traite : les coordonnées sont effacées, et les commandes restent sans les informations qui l'identifient. »
- Interpretation: a buyer cannot delete her own account in V1 (H19). On her request outside the application, only the admin can act; what the admin does is a deactivation, not an erasure (D122, D123), which replaces the "effacées" of the matched option.

**D122** — Source: Human (Q122).
- Question (Q122): « Quand l'admin supprime les données d'une acheteuse, que devient une restriction du paiement à la livraison sur son numéro (D38, D104) ? »
- Answer: « Ce sera une supression logiue, une désactivation »
- Interpretation: the admin's "deletion" of a buyer is a logical deletion (deactivation). Her data stay physically in the database (and in backups and logs). Effects: D123.

**D123** — Source: Human (Q123).
- Question (Q123): « Quand l'admin désactive une acheteuse, qu'est-ce qui change ? »
- Answer: « B »
- Chosen option (B): « Comme A, mais ses coordonnées et ses avis sont masqués partout : chez les vendeurs et vendeuses, et pour le public. Seule la restriction continue. »
- Option A, referenced by B: « Elle ne peut plus se connecter à son compte. Tout le reste continue : la restriction sur son numéro, ses coordonnées, toujours visibles des vendeurs et vendeuses sur les anciennes commandes (D118), ses avis, toujours publiés. Elle peut encore commander sans compte avec son numéro (D102, D104). »
- Option not chosen: (C) « Comme B, et elle ne peut plus commander du tout avec ce numéro. »
- Interpretation: a deactivated buyer can no longer log in; her contact details are hidden from sellers and her reviews hidden from the public; a cash-on-delivery restriction on her number still applies; she can still order without account with her number.

#### Sample data (seed)

**D124** — Source: Human (Q124).
- Question (Q124): « Le site de production contiendra-t-il des données d'exemple : produits, vendeurs ou vendeuses, catégories fictifs ? »
- Answer: « B. Oui, au lancement »
- Chosen option (B): « Oui, au lancement, pour que le site ne paraisse pas vide. Elles sont retirées plus tard. »
- Interpretation: production starts with sample data (fictitious products, sellers, categories) so the site does not look empty; they are removed later.

**D125** — Source: Human (Q125).
- Question (Q125): « Une acheteuse peut-elle commander un produit d'exemple ? »
- Answer: « Option A »
- Chosen option (A): « Non. Les produits d'exemple sont visibles, mais marqués comme exemples et non commandables. »
- Interpretation: sample products are visible, marked as samples, and cannot be ordered. Hence no order, amount due or review can depend on them (D109).

**D126** — Source: Human (Q126).
- Question (Q126): « Qui retire les données d'exemple, et quand ? »
- Answer: « A »
- Chosen option (A): « L'admin, quand il le décide, toutes en une seule fois. »
- Interpretation: the admin removes all sample data at once, when he decides.

**D127** — Source: Human (Q127).
- Question (Q127): « Au moment du retrait (D126), si une vraie donnée dépend d'un élément d'exemple, que se passe-t-il ? »
- Answer: « Option A »
- Chosen option (A): « Le retrait est refusé tant qu'un vrai produit est rangé dans une catégorie d'exemple. L'admin doit d'abord le déplacer. Les clics sur les produits d'exemple sont retirés avec eux. »
- Interpretation: removal is refused while a real product sits in a sample category; the admin moves it first. WhatsApp clicks counted on sample products are removed with them.
- Update after the critical review (interpretation above unchanged): no real data can depend on a sample seller, who has no usable account and only sample products (D155).

**D128** — Source: Human (Q128).
- Question (Q128): « Le retrait des données d'exemple est-il une vraie suppression, ou une désactivation comme pour les acheteuses (D123) ? »
- Answer: « A. Vraie suppression »
- Chosen option (A): « Une vraie suppression : les données d'exemple disparaissent de la base. C'est irréversible, et l'opération suivra la procédure G-Irr d'`AGENTS.md`. »
- Interpretation: sample data are physically deleted from the database; irreversible, prepared and run under G-Irr. They remain in backups taken before the removal.
- Update after the final review (stale reference, interpretation above unchanged): the removal is an admin action in the application (D139), with an inventory then a confirmation button (D140, D142); G-Irr governs the building of that action, not each run in production (D141).

**D139** — Source: Human (Q139). Completes D126.
- Question (Q139): « Comment se fait concrètement le retrait des données d'exemple ? »
- Answer: « A »
- Chosen option (A): « Par une action dans l'application. L'admin la déclenche lui-même depuis le back-office. »
- Options not chosen: (B) « Par une opération technique lancée par l'agent quand tu la demandes. Elle n'existe pas dans l'application. »
- Interpretation: removing the sample data is an action of the application, triggered by the admin from the back-office. What it shows or requires before deleting: D140.

**D140** — Source: Human (Q140). Completes D139.
- Question (Q140): « Que doit montrer ou exiger l'application avant de supprimer les données d'exemple ? Tu peux choisir plusieurs options. »
- Context given with the question: « Le refus de D127 s'applique déjà dans tous les cas : le retrait est impossible tant qu'un vrai produit est rangé dans une catégorie d'exemple. »
- Answer: « A »
- Chosen option (A): « Afficher l'inventaire de ce qui sera supprimé : le nombre de produits, de vendeurs et vendeuses, de catégories et de clics WhatsApp d'exemple. »
- Options not chosen: (B) « Dire clairement que l'opération est définitive et ne peut pas être annulée depuis l'application. », (C) « Exiger une confirmation renforcée, par exemple taper un mot précis, et pas un simple clic. », (D) « Exiger qu'une sauvegarde complète de la base ait été faite juste avant, par l'application ou par une procédure technique. », (E) « Rien de plus que le refus de D127 et une confirmation simple. »
- Interpretation: before deleting, the application shows the inventory of what will be deleted (counts of sample products, sellers, categories and WhatsApp clicks). No irreversibility warning, reinforced confirmation or backup prerequisite is required by the application. Whether the removal still needs some confirmation step after the inventory is not stated (option E, which named a simple confirmation, was not chosen). Relation to D128's reference to G-Irr: D141.
- Update after the final review (stale reference, interpretation above unchanged): the confirmation step is settled by D142 (single-click button below the inventory).

**D141** — Source: Human (Q141). Clarifies D128 after D139.
- Question (Q141): « Que devient le renvoi à G-Irr de D128, maintenant que l'admin déclenche lui-même le retrait dans l'application (D139) ? »
- Answer: « A »
- Chosen option (A): « G-Irr s'applique à la **construction** de cette action. Avant de la livrer, l'agent la répète sur une copie jetable : inventaire, empreinte avant et après, restauration testée. Ensuite, l'admin l'utilise en production sans passer par l'agent. »
- Options not chosen: (B) « G-Irr s'applique aussi au **moment du retrait en production**. L'admin ne déclenche l'action qu'après une sauvegarde complète faite par l'agent et ta validation. L'action de l'application dépend alors d'une étape faite hors de l'application. », (C) « Le renvoi à G-Irr est retiré. Seules D127 et D140 s'appliquent. »
- Interpretation: G-Irr governs building the removal action: before delivery, the agent rehearses it on a throwaway copy (inventory, fingerprint before and after, tested restore) and waits for the human's validation. In production, the admin runs it without the agent and without a backup prerequisite.

**D142** — Source: Human (Q142). Completes D140.
- Question (Q142): « Après l'affichage de l'inventaire (D140), comment l'admin lance-t-il la suppression ? »
- Answer: « A »
- Chosen option (A): « Avec un bouton de confirmation affiché sous l'inventaire. Un clic suffit. »
- Options not chosen: (B) « L'inventaire et la suppression se font en un seul geste : la suppression est lancée et l'inventaire s'affiche en même temps, comme compte rendu. »
- Interpretation: the inventory is shown first; the removal starts only when the admin clicks a confirmation button below it (single click). This settles the open point noted in D140's interpretation.
- Update after the critical review (interpretation above unchanged): D140, D141 and D142 are confirmed unchanged (D156).

#### Actors

**D143** — Source: Human (Q143).
- Question (Q143): « « Admin » et « gérant » sont-ils un seul rôle ou deux ? »
- Context given with the question: « Les deux mots apparaissent dans tes réponses et dans mes questions : « l'admin ou le gérant (moi) » (D1), « Toi (ou le gérant) » (D5), « L'admin (toi, ou le gérant) » (D44). »
- Answer: « B »
- Chosen option (B): « C'est le même rôle, mais plusieurs personnes peuvent l'avoir, par exemple toi et un gérant. Chacune a son propre compte et exactement les mêmes droits. »
- Options not chosen: (A) « C'est le même rôle et la même personne. « Gérant » est un autre mot pour « admin », c'est-à-dire toi. L'application n'a qu'un compte admin. », (C) « Ce sont deux rôles distincts : le gérant a moins de droits que l'admin. Il faudra alors préciser lesquels. »
- Interpretation: there is a single admin role; several people may hold it, each with a personal account and identical rights. Every "the admin" in this report means any person holding the admin role.

**D144** — Source: Human (Q144). Completes D143.
- Question (Q144): « Puisque plusieurs personnes peuvent être admin (D143), l'application garde-t-elle la trace de quel admin a fait chaque action ? »
- Context given with the question: « Il s'agit par exemple d'enregistrer un reversement, une livraison ou l'arrivée des espèces, d'accepter un retour, de valider un prix, d'annuler une commande ou de retirer les données d'exemple. »
- Answer: « A »
- Chosen option (A): « Oui, pour toutes les actions d'un admin. Chacune est enregistrée avec la personne qui l'a faite et l'heure. »
- Options not chosen: (B) « Oui, mais seulement pour certaines actions. Il faudra alors préciser lesquelles. », (C) « Non. L'application enregistre seulement qu'« un admin » a agi. »
- Interpretation: every action taken by an admin is recorded with the admin who took it and the time. How long this trail is kept and who can read it: OQ22.

**D145** — Source: Human (Q145).
- Question (Q145): « Une même personne peut-elle être à la fois admin et vendeur ou vendeuse, et si oui, valider ses propres changements ? »
- Context given with the question: « Les faits : le fondateur est un vendeur comme les autres (D11). Ses baisses de stock et ses changements de prix attendent la validation d'un admin (D67, D69). S'il est aussi admin, il pourrait valider lui-même ses propres changements. »
- Answer: « C »
- Chosen option (C): « Non. Une personne est soit admin, soit vendeur ou vendeuse. »
- Options not chosen: (A) « Oui. Une même personne peut avoir les deux rôles et valider ses propres changements. », (B) « Oui, une même personne peut avoir les deux rôles. Mais ses changements de vendeur doivent être validés par un **autre** admin. S'il n'y a qu'un seul admin, ils restent alors en attente. »
- Interpretation: the admin and seller roles are mutually exclusive for a person. How this applies to the founder (D11): D146.
- Update after the final review (stale reference, interpretation above unchanged): D146 makes the exclusion apply per account in the application: the founder holds a seller account and a separate admin account.

**D146** — Source: Human (Q146, clarified by Q147).
- Question (Q146): « Comment D145 s'applique-t-elle au fondateur ? »
- Context given with the question: « Les faits : D11 fait du fondateur un vendeur comme les autres, avec ses produits, son dû et son solde. D145 interdit qu'une même personne soit à la fois admin et vendeur ou vendeuse. Ta réponse à Q1 désigne l'admin ou le gérant par « moi ». Je ne sais pas si le fondateur, c'est toi. »
- Options offered: (A) « Le fondateur n'est que vendeur. Il n'a pas de compte admin. », (B) « Le fondateur est admin. Ses produits sont rattachés à un compte vendeur tenu par une autre personne, qui le gère pour lui. », (C) « On revient sur D145 pour le fondateur. Il est à la fois admin et vendeur, et il faut alors trancher la validation de ses propres changements (A ou B de Q145). »
- Answer: « Bon ça la pensée réelle mais dans le système il aura un compte vendeurs comme les autres vendeuses »
- Clarification question (Q147): « Dans l'application, le fondateur a un compte vendeur comme les autres. A-t-il aussi un compte admin, séparé ? »
- Answer: « B »
- Chosen option (B of Q147): « Oui. Il a deux comptes séparés, un vendeur et un admin. L'application les traite comme deux personnes différentes. Avec son compte admin, il peut donc valider les changements faits avec son compte vendeur. »
- Option not chosen (A of Q147): « Non. Dans l'application, le fondateur n'a qu'un compte vendeur. Ses changements de prix et ses baisses de stock sont validés par une autre personne qui a le rôle admin. »
- Interpretation: in the application, the founder holds two separate accounts, a seller account like the other sellers' and an admin account; the application treats them as two different people. D145 therefore applies per account in the system: no single account holds both roles. Accepted consequence: through his admin account, the founder can validate the price changes and stock decreases made with his seller account (D67, D69); the trail of D144 shows the admin account that validated.
- Update after the critical review (interpretation above unchanged): confirmed; the application keeps no link between the two accounts (D152).

**D148** — Source: Human (Q148). (No D147: Q147 clarifies D146.)
- Question (Q148): « « Acheteuse » et « client » désignent-ils la même personne, et quel terme français retient-on ? »
- Context given with the question: « Tes réponses et mes questions emploient surtout « acheteuse ». Le build plan parle aussi de « client ». Le nom anglais dans le code serait `Buyer`. »
- Answer: « B »
- Chosen option (B): « C'est la même personne. Le terme retenu est « client » (ou « cliente »). »
- Options not chosen: (A) « C'est la même personne. Le terme retenu est « acheteuse » (ou « acheteur »). », (C) « Ce sont deux notions différentes. Il faudra alors préciser la différence. »
- Interpretation: "acheteuse" and "client" name the same actor; the business term is « client » / « cliente ». Earlier quotes keep « acheteuse » as written. The English code name is settled with the glossary.

**D149** — Source: Human (Q149).
- Question (Q149): « Comment distingue-t-on « commande » et « livraison » ? »
- Context given with the question: « Les faits : une commande donne une seule livraison, faite par un livreur qui passe chez chaque vendeur ou vendeuse (D13). Une absence ou un refus mène à l'annulation, pas à une deuxième tentative (D38, D41). »
- Answer: « A »
- Chosen option (A): « Ce sont deux notions distinctes, liées une pour une. La commande, c'est ce que le client ou la cliente achète. La livraison, c'est le trajet du livreur qui la remet. Une commande a au plus une livraison. »
- Options not chosen: (B) « C'est la même chose : « livraison » est un autre mot pour « commande ». », (C) « Ce sont deux notions distinctes, et une commande peut avoir plusieurs livraisons. On revient alors sur D13. »
- Interpretation: an order (what the customer buys) and a delivery (the courier's trip that hands it over) are distinct notions; an order has at most one delivery (none when cancelled before pickup).

#### Glossary terms

The glossary list itself (28 terms) was shown at Q151 (« Me donnes-tu ton « oui » pour écrire ces 28 termes dans `GLOSSARY.md` ? »); answer: « oui ». It is written in `GLOSSARY.md` and is not a decision (no D151).

**D150** — Source: Human (Q150).
- Question (Q150): « Quel terme français désigne `Seller` dans le métier et dans le glossaire ? »
- Context given with the question: « Le handoff note que tu emploies « vendeur ou vendeuse ». Tes réponses disent aussi parfois « vendeuse » seul (D1) ou « vendeur » seul (D11). Par cohérence avec D148 (« client » / « cliente »), voici les options : »
- Answer: « A »
- Chosen option (A): « « vendeur » / « vendeuse », les deux formes. »
- Options not chosen: (B) « « vendeuse » seulement. », (C) « « vendeur » seulement. »
- Interpretation: the business term for `Seller` is « vendeur » / « vendeuse », both forms.

#### Edge cases

**D129** — Source: Human (Q129). [HUMAIN] Resolves OQ4.
- Question (Q129): « Les frais de livraison remboursés sont partagés à parts égales entre les vendeurs et vendeuses de la commande (D25). Le partage tombe parfois mal : par exemple 2 000 FCFA entre 3, soit 666,67 FCFA chacun, sans centimes en FCFA. Qui supporte le reste ? »
- Answer: « B »
- Chosen option (B): « Chacun paie 667 FCFA, soit 2 001 FCFA au total. Japandina garde le franc en trop. »
- Interpretation: each seller's share of refunded delivery fees is rounded up to the whole franc; Japandina keeps the excess.

**D130** — Source: Human (Q130). [HUMAIN] Resolves OQ6.
- Question (Q130): « Les frais de livraison ne sont remboursés que si tous les articles de la commande sont retournés (D23). Une acheteuse peut demander le retour de ses articles un par un, par des demandes séparées dans les 24 h. Les frais sont-ils remboursés quand le dernier retour fait que toute la commande est retournée ? »
- Answer: « A »
- Chosen option (A): « Oui. Quand tous les articles de la commande ont été remboursés, même par des demandes séparées, les frais de livraison sont remboursés à leur tour. »
- Interpretation: once every item of the order has been refunded, even through separate requests, the delivery fees are refunded too (and charged to the sellers per D24, D25, D129).

**D131** — Source: Human (Q131). [HUMAIN] Resolves OQ7 for online payment.
- Question (Q131): « Une commande **payée en ligne** est refusée à la porte pour un motif de retour : article abîmé, ou qui n'est pas le bon (D4). D37 dit que ce refus suit les règles de retour. Or le délai de retour part d'une livraison enregistrée (D18, D32), et l'article n'a jamais été remis. Comment ce cas se déroule-t-il ? »
- Answer: « Option A »
- Chosen option (A): « L'admin enregistre la livraison et une demande de retour datée de l'heure du refus (D80). Le livreur rapporte l'article chez son vendeur ou sa vendeuse. Si l'admin accepte le retour (D5), l'article est considéré comme rendu à l'heure de ce dépôt, et le remboursement suit (D29). »
- Interpretation: the admin records the delivery and a return request timed at the refusal; the courier takes the item back to its seller; if the admin accepts the return, the item counts as handed back at that drop-off, and the refund follows.

**D132** — Source: Human (Q132). Completes OQ7 for cash on delivery.
- Question (Q132): « Même cas, mais pour une commande **payable à la livraison** : l'acheteuse refuse à la porte pour un motif de retour (D4), et elle n'a encore rien payé. Que se passe-t-il ? »
- Answer: « A. Sans restriction »
- Chosen option (A): « L'admin annule la commande (D33). L'acheteuse ne doit rien et les articles retournent chez leurs vendeurs ou vendeuses. Comme le motif est valable, elle n'est pas restreinte. »
- Interpretation: a cash-on-delivery order refused at the door for a return reason is cancelled; the buyer owes nothing; the items go back; no restriction (unlike D38).

**D133** — Source: Human (Q133).
- Question (Q133): « Une commande contient plusieurs articles, et un seul est abîmé ou n'est pas le bon. L'acheteuse peut-elle refuser cet article à la porte et garder les autres ? »
- Answer: « Option B »
- Chosen option (B): « Non. Elle accepte toute la commande, puis demande le retour de l'article dans les 24 h (D79). Ou bien elle refuse toute la commande. »
- Interpretation: no partial refusal at the door: the buyer accepts the whole order (then requests a return within 24 h) or refuses it whole (D131 or D132).

**D134** — Source: Human (Q134). Resolves OQ11 (first part).
- Question (Q134): « L'admin ajoute une première sous-catégorie à une catégorie qui contient déjà des produits. Or un produit est toujours rangé au niveau le plus bas (D52). Que se passe-t-il ? »
- Answer: « C »
- Chosen option (C): « Les produits passent automatiquement dans la nouvelle sous-catégorie. »
- Interpretation: when a category gets its first subcategory, its products move automatically into it.

**D135** — Source: Human (Q135). Resolves OQ11 (second part).
- Question (Q135): « L'admin veut supprimer une catégorie ou une sous-catégorie qui contient des produits (D51). Que se passe-t-il ? »
- Answer: « A »
- Chosen option (A): « C'est impossible tant qu'elle contient des produits. L'admin doit d'abord les déplacer. »
- Interpretation: a category or subcategory holding products cannot be deleted; the admin moves the products first.

**D136** — Source: Human (Q136). [HUMAIN] Resolves OQ17 (first part).
- Question (Q136): « Que veut dire « retirer » un produit (D66, D71), et que deviennent les commandes en cours qui le contiennent ? »
- Answer: « Option B »
- Chosen option (B): « Retirer, c'est masquer, et l'admin annule les commandes en cours qui le contiennent (D33). »
- Interpretation: withdrawing a product hides it (it stays in the database); the admin cancels the orders in progress (before delivery) containing it. Consequences noted with the human: the whole order is cancelled, other sellers' items included (D36); if paid online, only the items' price is refunded (D35).
- Update after the critical review (interpretation above unchanged): delivered orders and returns in progress are not affected (D159).

**D137** — Source: Human (Q137). [HUMAIN] Resolves OQ17 (second part).
- Question (Q137): « Un vendeur ou une vendeuse retire une variante (D70, D72), et des commandes en cours la contiennent. Que se passe-t-il ? »
- Context given with the question: « Si l'option A était choisie, un vendeur ou une vendeuse pourrait faire annuler une commande en cours simplement en retirant une variante. »
- Answer: « A »
- Chosen option (A): « Comme pour un produit retiré (D136) : la variante est masquée, et l'admin annule les commandes en cours qui la contiennent. »
- Interpretation: a removed variant is hidden; the admin cancels the orders in progress containing it. Accepted workaround: a seller can cause an order's cancellation by removing a variant.
- Update after the critical review (interpretation above unchanged): delivered orders and returns in progress are not affected (D159).

### Critical review follow-ups (D152–D158)

Documents read before this part: `docs/handoff/2026-12-05-0001-foundation-grilling-closed.md`, this report (whole) and `GLOSSARY.md`. No `docs/adr/` and no accepted spec exist. The points come from a critical review of this report, triaged by the human; only the triaged points were asked. The reviewer's point on R3 (no reopening criterion) was not asked: Q138 already sets it.

**D152** — Source: Human (Q152). Confirms D146.
- Question (Q152): « Ce cas est-il une exception voulue ? »
- Context given with the question: « Le fondateur a deux comptes séparés, un compte vendeur et un compte admin (D146). L'application les traite comme deux personnes différentes. L'option que tu as choisie à Q147 dit : « Avec son compte admin, il peut donc valider les changements faits avec son compte vendeur. » Ces changements sont ses changements de prix (D67) et ses baisses de stock (D69). La trace de D144 montre quel compte admin a validé. »
- Options offered: (A) « Oui, c'est voulu. Le compte admin du fondateur peut valider les changements de prix et les baisses de stock de son propre compte vendeur. D146 reste tel quel. », (B) « Non. Les changements du compte vendeur du fondateur doivent être validés par un admin autre que lui. S'il est le seul admin, ils restent en attente. Pour cela, l'application doit savoir quel compte admin appartient à la même personne que ce compte vendeur, alors que D146 les traite comme deux personnes différentes. », (C) « Autre : précise ta réponse. »
- Answer: « De toute façon on ne peut pas savoir si le compt vendeur est aussi l'admin. Comme j'ai dit ce sont deux entités différentes. LE système ne fait pas de liaison entre eux. »
- Interpretation: D146 stands unchanged. The application keeps no link between a seller account and an admin account, so it can neither detect nor prevent the founder's admin account validating changes made by his seller account. Accepted consequence; no extra rule.

**D153** — Source: Human (Q153). [HUMAIN] Completes D3, D17, D21.
- Question (Q153): « Qui supporte cette perte ? »
- Context given with the question: « Prenons une commande en paiement à la livraison. Elle est livrée, et l'admin a enregistré la livraison. La cliente a remis les espèces au livreur, mais le livreur ne les reverse jamais à Japandina. […] Telles quelles, ces règles font que l'article n'entre jamais dans le dû du vendeur ou de la vendeuse : la perte retombe sur lui ou sur elle. »
- Answer: « A. »
- Chosen option (A): « Le vendeur ou la vendeuse. L'article n'entre jamais dans son dû. Les règles restent telles quelles, et Japandina récupère l'argent auprès du livreur hors de l'application, si elle le peut. »
- Option not chosen: (B) « Japandina. L'admin peut enregistrer que le paiement de cette commande est perdu. L'article entre alors dans le dû comme s'il était payé (D3), et Japandina supporte la perte. »
- Interpretation: when a courier never hands over the cash of a delivered cash-on-delivery order, the payment is never recorded (D21), so the item never enters the seller's amount due (D3): the seller bears the loss. Japandina recovers the money from the courier outside the application if it can (D17). No "payment lost" record in the application.

**D154** — Source: Human (Q154). Completes D7, D9, D29.
- Question (Q154): « Que devient le retour ? »
- Context given with the question: « Un retour est accepté (D5), puis l'article est rendu au vendeur ou à la vendeuse, et l'admin l'enregistre (D30). Ce rendu déclenche le remboursement par le prestataire d'origine, Wave ou Orange Money (D7, D29). Mais ce remboursement échoue, ou le prestataire le refuse. »
- Answer: « A »
- Chosen option (A): « Il reste « à rembourser ». L'admin convient d'un autre moyen avec la cliente, la rembourse hors de l'application, puis enregistre le remboursement (montant, date, moyen), comme en D9. »
- Options not chosen: (B) « Il reste « à rembourser ». L'admin relance le remboursement par le même prestataire jusqu'à ce qu'il aboutisse, sans autre moyen possible. », (C) « Comme A ou B au choix de l'admin. Il peut relancer le remboursement par le prestataire, ou rembourser hors de l'application et l'enregistrer. »
- Interpretation: when a Wave or Orange Money refund fails or is refused by the provider, the return stays "to be refunded"; the admin agrees another means with the customer, refunds her outside the application and records the refund (amount, date, means), as in D9. No retry through the provider is required by the business rule.

**D155** — Source: Human (Q155). Completes D125, D127.
- Question (Q155): « Que se passe-t-il si une vraie donnée dépend d'un vendeur ou d'une vendeuse d'exemple ? »
- Answer: « B »
- Chosen option (B): « Le cas ne peut pas se produire. Un vendeur ou une vendeuse d'exemple n'a pas de compte utilisable pour se connecter, et seuls des produits d'exemple peuvent lui être rattachés. »
- Options not chosen: (A) « Comme D127 : le retrait est refusé tant qu'une vraie donnée dépend d'un vendeur ou d'une vendeuse d'exemple. L'admin doit d'abord la rattacher ailleurs ou la retirer. », (C) « Les vraies données qui en dépendent sont supprimées avec lui ou avec elle. »
- Interpretation: a sample seller has no account usable to log in, and only sample products can be attached to a sample seller. No real data can depend on a sample seller; D127 (sample categories) remains the only refusal case of the removal.

**D156** — Source: Human (Q156). Confirms D140, D141, D142.
- Question (Q156): « Maintiens-tu ces décisions ? »
- Context given with the question: the facts of D128, D139, D140, D141 and D142, and « Tu n'avais pas retenu trois options de Q140 : l'avertissement que l'opération est définitive (B), la confirmation renforcée (C) et la sauvegarde préalable (D). Le relecteur pose de nouveau la question. »
- Answer: « A »
- Chosen option (A): « Oui, tout reste tel quel : l'inventaire, puis un clic suffit. »
- Options not chosen: (B) « On ajoute une confirmation renforcée : taper un mot précis, et pas un simple clic. », (C) « On ajoute une sauvegarde préalable obligatoire : la suppression n'est possible qu'après une sauvegarde complète de la base faite juste avant. », (D) « On ajoute B et C. »
- Interpretation: D140, D141 and D142 stand: in production, the sample data removal shows the inventory, then a single click deletes; no reinforced confirmation, no backup prerequisite, no irreversibility warning.

**D157** — Source: Human (Q157). Confirms D69.
- Question (Q157): « Acceptes-tu ce cas tel quel ? »
- Context given with the question: « Une hausse de stock faite par un vendeur ou une vendeuse s'applique tout de suite, sans validation (D69). Il ou elle peut donc annoncer plus de stock que ce qu'il ou elle a vraiment. Les articles en trop restent commandables. Ces commandes finissent annulées pour rupture (D33) : la commande entière est annulée, articles des autres vendeurs ou vendeuses compris (D36). Si la commande a été payée en ligne, seul le prix des articles est remboursé, jamais les frais de livraison (D35). »
- Answer: « A »
- Chosen option (A): « Oui, tel quel. L'admin traite chaque commande concernée par une annulation pour rupture. »
- Option not chosen: (B) « Non. Une hausse de stock attend elle aussi la validation de l'admin, comme une baisse. »
- Interpretation: a seller's stock increase still applies immediately (D69 unchanged). Orders beyond the real stock are cancelled by the admin as stock-outs, with D35 and D36. Accepted risk.

**D158** — Source: Human (Q158). Confirms three deductions, recorded below as D158a–D158c.
- Question (Q158): « Confirmes-tu ces trois déductions ? »
- Deductions submitted (French, as displayed):
  - a. « D38, D41, D98 et D132 sont des exceptions explicites à D33. D33 dit que seul l'admin annule, avant la livraison, et pour une raison venant de Japandina. Or ces quatre décisions prévoient des annulations qui sortent de ce cadre : une annulation à la livraison (refus, absence, refus pour un motif de retour) ou une annulation automatique. »
  - b. « Une restitution enregistrée en retard (D82), alors que l'article est déjà entré dans le dû, se corrige comme en D80. Le dû est corrigé, et le solde peut devenir négatif (D26). »
  - c. « Une commande à plusieurs vendeurs ou vendeuses peut être prête en partie seulement. Comme l'admin enregistre lui-même que les articles sont prêts (D74), et que l'annulation porte toujours sur toute la commande (D36), il attend ou il annule toute la commande (D13, D36, D74). »
- Answer: « A »
- Chosen option (A): « Oui, les trois. »
- **D158a** — Deduced (D33, D38, D41, D98, D132), confirmed by the human (Q158): D38, D41, D98 and D132 are explicit exceptions to D33. D38, D41 and D132 are cancellations at delivery (refusal, absence, refusal for a return reason); D98 is an automatic cancellation by the application.
- **D158b** — Deduced (D80, D82, D26), confirmed by the human (Q158): when a timely hand-back is recorded late (D82) after the item has entered the amount due, it is corrected as in D80: the amount due is corrected and the balance may go negative (D26).
- **D158c** — Deduced (D13, D36, D74), confirmed by the human (Q158): when an order with several sellers is only partly ready, the admin either waits until every item is ready or cancels the whole order; no partial readiness, pickup or cancellation.

### Deduced — critical review follow-ups

- **D159** — Deduced (D136, D137, D78, D19, D29): hiding a product (D136) or a variant (D137) affects neither delivered orders nor returns in progress. Only orders in progress before delivery are cancelled; a delivered order and its returns (request, decision, hand-back, refund) follow their own rules unchanged.
- **D160** — Deduced (D98, D90 option F, D92 option B): the automatic cancellation of D98 triggers the "order cancelled" notifications to the customer (D90, option F) and to each seller with items in the order (D92, option B).

### Cancellation review (D161–D165)

Documents read before this part: this report (whole) and `GLOSSARY.md`, right after the G1 validation. Started because the glossary definition of "Cancellation" ("before its delivery") contradicted D158a. Numbering note: from here `Dn` no longer matches `Qn` (D161 ↔ Q159, D162 ↔ Q160, D163 ↔ Q162, D164 ↔ Q163, D165 ↔ Q164). Q161 approves a glossary change and is not a decision.

**D161** — Source: Human (Q159).
- Question (Q159): « Cette liste des cas d'annulation est-elle complète ? »
- Context given with the question: the inventory of ten cancellation cases: (1) Japandina-side reason before delivery (D33); (2) online payment taken with stock at 0 (D63); (3) stock announced above the real stock (D69, D157); (4) product withdrawn by the admin (D136); (5) variant removed by a seller (D137); (6) order only partly ready (D158c); (7) automatic cancellation after 10 h "to confirm" (D98, D99); (8) cash on delivery, refusal without reason or absence, with restriction (D38); (9) online payment, customer absent (D41); (10) cash on delivery, refusal for a return reason, without restriction (D132). It also listed two situations covered nowhere: « Une commande récupérée par le livreur, puis empêchée avant d'arriver chez la cliente par une raison venant de Japandina, du livreur ou d'un vendeur ou d'une vendeuse : article perdu ou abîmé en route, livreur qui ne livre pas… » and « L'annulation, par l'admin, d'une commande payée en ligne pour une raison qui ne vient pas de Japandina. »
- Answer: « A. Complète »
- Chosen option (A): « Oui, elle est complète. On revoit ensuite les règles de ces dix cas. »
- Options not chosen: (B) « Non. Il manque des cas : précise lesquels, y compris parmi les deux cas « non couverts » ci-dessus. », (C) « Non. Certains cas ne doivent pas être des annulations : précise lesquels. »
- Interpretation: the ten listed cases are the order cancellation cases; the two uncovered situations are not cancellation cases.
- Correction after D163 (validated by the human, Q162): an eleventh case is added, an order picked up and not delivered for a reason not coming from the customer. Answer and interpretation above unchanged.

**D162** — Source: Human (Q160).
- Question (Q160): « Lesquels de ces cas veux-tu modifier ? Plusieurs choix sont possibles. »
- Answer: « A »
- Chosen option (A): « Aucun. Les dix cas restent tels quels, et on ne corrige que la définition du glossaire. »
- Option not chosen: (B) « Ceux-ci : donne les numéros, et ce que tu veux changer si tu le sais déjà. »
- Interpretation: none of the ten cancellation cases changes; only the glossary definition of "Cancellation" is corrected.

**Q161 (glossary approval, no decision)** — Question: « Me donnes-tu ton « oui » pour écrire cette définition dans `GLOSSARY.md` ? » Answer: « A. Oui, telle quelle ». Chosen option (A): « Oui, telle quelle. » Definition written in `GLOSSARY.md`: "The ending of a whole order, never at the customer's request: by the admin before delivery, by the admin at delivery after a delivery refusal or absence, or automatically when left unconfirmed (D33, D36, D38, D41, D98, D132, D158a)."

**D163** — Source: Human (Q162). Corrects D161; completes D33.
- Question (Q162): « Que fait-on de ce cas ? »
- Context given with the question: « Tu as confirmé que la liste des dix cas est complète (D161). Une situation reste pourtant sans règle : une commande récupérée par le livreur, qui n'arrive jamais chez la cliente pour une raison qui ne vient pas d'elle. Par exemple, un article est perdu ou abîmé en route, ou le livreur ne livre pas. »
- Options offered: (A) « On le note comme question ouverte métier, non bloquante, à trancher plus tard. », (B) « On le note comme question ouverte métier, **bloquante** : il faut le trancher avant que `/to-spec` puisse construire les statuts de commande. », (C) « On le tranche maintenant : je te pose les questions nécessaires, une à la fois. », (D) « Autre : précise ta réponse. »
- Answer: « O va compter ça comme une annulation mais les comptes avec le livreur se font toujours hors appli »
- Interpretation: an order picked up by the courier that does not reach the customer for a reason not coming from her (item lost or damaged en route, courier not delivering…) is cancelled by the admin: an eleventh cancellation case, after pickup and before any delivery. Accounts with the courier stay outside the application (D17).
- Deduced (D35): if the order was paid online, only the items' price is refunded, never the delivery fees.
- Deduced (D38): the customer is not restricted; the restriction follows only a refusal or an absence.

**D164** — Source: Human (Q163). [HUMAIN]
- Question (Q163): « Qui supporte la perte de cet article ? »
- Context given with the question: « Dans ce onzième cas, un article perdu ou abîmé en route ne revient jamais vendable chez son vendeur ou sa vendeuse. Il n'a pas été livré, donc il n'entre jamais dans le dû (D3). Selon D64, son stock revient seulement quand l'admin enregistre que l'article est revenu chez son vendeur ou sa vendeuse. »
- Answer: « A. Le vendeur »
- Chosen option (A): « Le vendeur ou la vendeuse. L'article n'entre jamais dans son dû, comme en D153. Japandina se retourne vers le livreur hors de l'application, si elle le peut. »
- Option not chosen: (B) « Japandina. L'admin enregistre l'article comme perdu en route, et son prix entre dans le dû du vendeur ou de la vendeuse. »
- Interpretation: the loss of an item lost or damaged en route is borne by its seller: the item never enters the amount due; Japandina turns to the courier outside the application if it can. No "lost en route" record in the application.
- Deduced (D64): a lost item is never recorded as back with its seller, so its stock does not come back.

**D165** — Source: Human (Q164). Amends D64 for cancellations en route.
- Question (Q164): « Que devient le stock d'un article qui revient après une annulation en route ? »
- Answer: « A. Comme D65 »
- Chosen option (A): « Comme D65 : l'admin indique si l'article est revendable, et le stock revient seulement si la réponse est oui. »
- Option not chosen: (B) « Comme D64 tel quel : le stock revient dès que l'admin enregistre le retour de l'article. »
- Interpretation: after a cancellation en route (D163), when an item comes back to its seller, the admin records whether it is resellable; stock comes back only if it is.

## Open questions

- **OQ1** — technical, non-blocking for the grilling, for `/architect`: verify that Wave and Orange Money allow refunds through their API (D7). If one does not, D7 goes back to the human for that method. See also OQ12, OQ13. Corrected after D39 (validated by the human): Stripe removed, bank card is not a V1 payment method (H9).
- **OQ2** — RESOLVED by D39 (moot: bank transfer is not a V1 payment method), deferred as R2 (validated by the human). Was: blocking, attached to topic 2 (V1 payment methods): refund of a bank-transfer payment. Asked as Q8 (« Comment rembourse-t-on une acheteuse qui a payé par virement ? »); the answer was « C. », chosen option (C): « Sans objet. Le virement sort du périmètre de la V1. La question reviendra alors avec le sujet 2, sur les moyens de paiement. »
- **OQ3** — RESOLVED by D59. Was: who sees a seller's balance (admin only, or each seller for her own) (D2).
- **OQ4** — RESOLVED by D129. Was: blocking for the refund computation: remainder of an uneven equal split of refunded delivery fees (e.g. 2 000 FCFA between 3 sellers) (D25). To ask with edge cases.
- **OQ5** — RESOLVED by D108. Was: non-blocking: can the cash-on-delivery restriction of a buyer be lifted, and by whom (D38). To ask with edge cases.
- **OQ6** — RESOLVED by D130. Was: blocking for D23: items of one order returned one after the other within the window; are delivery fees refunded when the last item makes the whole order returned. To ask with edge cases.
- **OQ7** — RESOLVED by D131 (online payment) and D132 (cash on delivery). Was: blocking for D37: how the return window (D18) applies to an item refused at the door for a return reason, since that item was never delivered. To ask with edge cases.
- **OQ8** — RESOLVED by D40. Was: an order paid online and refused without a reason is never delivered, so (D3) its items never enter the amount due; who keeps the price paid, and what becomes of the items?
- **OQ9** — RESOLVED by D41. Was: order paid online whose buyer is absent at delivery; D37 covers only the refusal; which rule applies?
- **OQ10** — RESOLVED by D90–D97. Was: blocking for notifications: which events notify the buyer, the seller and the admin, and through which channel (WhatsApp, SMS, email) (D43, D44). Depends on the order statuses (topic 3); asked after them.
- **OQ11** — RESOLVED by D134 and D135. Was: blocking for D52: what happens to the products of a category when the admin adds a first subcategory to it, or deletes a category (or subcategory) that holds products (D51, D52). To ask with edge cases.
- **OQ16** — technical, non-blocking for the grilling, for `/architect`: can Wave and Orange Money support a stock check right before the payment is validated, with no window where two payments go through (D62)? The residual case is decided (D63).
- **OQ17** — RESOLVED by D136 and D137. Was: blocking for D66, D70 and D72: what "withdrawing" a product means (hidden or deleted), and what happens to orders in progress that contain a withdrawn product or a removed variant. To ask with edge cases.
- **OQ18** — RESOLVED by D107. Was: non-blocking: email as third fallback (D97) needs an email address; is it asked of the buyer, optional or required, and what happens when there is none. To ask with the buyer-account topic.
- **OQ19** — technical, non-blocking, for `/architect`: what counts as "the WhatsApp message fails" (D94–D97) and triggers the SMS fallback, then the email fallback: a send error, a message not delivered after a delay, or another signal.
- **OQ20** — technical, non-blocking for the grilling, for `/architect`: how a buyer without account proves that an order is hers to follow it and request a return (D105): personal link, code sent to her phone, or another means.
- **OQ21** — technical, non-blocking for the grilling, for `/architect`: verifying that the person creating or using a buyer account owns its phone number, since the account gives access to every purchase linked to that number and to reviews (D104, D106, D110).
- **OQ22** — business, non-blocking: how long the trail of admin actions (D144) is kept, and who can read it (every admin, or only some).

### External open questions — non-blocking for the grilling, for `/architect` and `/scope`

Each one conditions the delivery of the features that depend on it.

- **OQ12** — Wave: merchant account and API access (D39, D42). Conditions online payment by Wave and its refunds (D7).
- **OQ13** — Orange Money: merchant account and API access (D39, D42). Conditions online payment by Orange Money and its refunds (D7).
- **OQ14** — WhatsApp Business API: verified business account, approved message templates, cost (D43). Conditions WhatsApp notifications.
- **OQ15** — SMS provider: choice and cost (D43). Conditions SMS notifications.

## Out of scope

- **H1** — Bank transfer as a V1 payment method (D39). Confirmed out of scope by D39 (validated by the human); was a candidate pending OQ2 / topic 2.
- **H2** — Payout execution inside the application (D1).
- **H3** — Courier accounting inside the application: fees owed to the courier and cash he holds (D17).
- **H4** — Courier account or access to the application (D16).
- **H5** — Free delivery above an order amount, in V1 (D22).
- **H6** — Cancellation by the buyer, or at the buyer's request (D33).
- **H7** — Partial cancellation of an order (D36).
- **H8** — Commission taken by Japandina (D20).
- **H9** — Bank card payment, in V1 (D39).
- **H10** — Product page visit statistics, in V1 (D46).
- **H11** — English, or any language other than French, in V1 (D48).
- **H12** — Buyer personalisation of an item at order time, in V1 (D56).
- **H13** — A final "completed" order status after delivery (D78).
- **H14** — Online payment for an order entered by the admin after a WhatsApp exchange (D86).
- **H15** — The courier's identity recorded in the application (D76).
- **H16** — Stock reservation while an online payment is pending (D61).
- **H17** — Any warranty handled in the application beyond the 24 h return window, electronics included, in V1 (D115).
- **H18** — Seller replies to reviews, or flagging of reviews in the application (D113).
- **H19** — A buyer deleting her own account, in V1 (D119).

## Deferred decisions

- **R1** — Who pays the courier when delivery is free (D22). Criterion: decide when free delivery enters scope (announced for V2).
- **R2** — Refund of a bank-transfer payment (OQ2, D8). Criterion: decide if bank transfer enters scope (D39, H1).
- **R3** — How the terms of sale apply to an order the admin enters after a WhatsApp exchange (D85, D116). Asked as Q117 (« Une commande saisie par l'admin après un échange WhatsApp (D85) ne passe pas par la case à cocher de D116. Comment les CGV s'appliquent-elles alors ? »); answer: « On verra après ». Criterion: not given yet; to ask the human when deferred decisions are reviewed. Leaves D116 without a rule for WhatsApp orders.
  - Criterion set by Q138 (replaces "not given yet"). Question (Q138): « À quel moment faudra-t-il trancher R3 ? » Answer: « C ». Chosen option (C): « Quand tu auras le texte des CGV, toi ou le conseil que tu choisiras (D116). » Options not chosen: (A) « Avant la construction de la saisie des commandes WhatsApp (D85). Cette fonction ne se construit pas tant que R3 n'est pas tranché. », (B) « Avant l'ouverture du site en production. La saisie WhatsApp peut être construite avant, mais pas mise en ligne sans réponse. », (D) « Après l'ouverture. Les commandes WhatsApp de la V1 fonctionnent sans acceptation des CGV enregistrée jusque-là. » Interpretation: R3 is reopened when the terms-of-sale text is available (from the human or the counsel he chooses). Neither the construction nor the launch of WhatsApp order entry is tied to R3.

## Glossary

Written to `GLOSSARY.md` after the human's « oui » to Q151 (28 terms). That list
supersedes the proposals kept here until then: « acheteuse » became « client » /
« cliente » (D148, code `Customer`), Seller is « vendeur » / « vendeuse » (D150),
and Admin, Customer, Order and Delivery were added from the actors topic
(D143, D148, D149). The proposal table is in the history of this file (commit
`3be0114`).
