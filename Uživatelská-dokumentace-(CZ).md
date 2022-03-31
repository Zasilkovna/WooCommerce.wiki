Jsme velmi rádi, že jste se rozhodli dozvědět více o bezplatném pluginu, který je vyvíjen a spravován přímo Zásilkovnou. Určitě byste rádi zjistili, jaké funkce Vám náš plugin nabízí. V následujícím textu naleznete kapitoly, které obsahují nejen přehled funkcí, ale také návod, jak plugin nastavit a používat. Pusťme se tedy do toho.

# Funkce

### Instalace našeho pluginu Vám umožní:

* Doručení na výdejní místa Zásilkovny (Česká republika, Slovensko, Maďarsko a Rumunsko.
* Doručení na výdejní místa dopravců v celé Evropě.
* Automatické odesílání objednávek do Zásilkovny na jedno kliknutí.
* U každé objednávky se po odeslání do Zásilkovny automaticky zobrazí číslo zásilky s proklikem na webovou stránku s trasováním zásilky.
* Tisk štítků, včetně štítků dopravců.
* Ověření věku 18+ můžete nastavit pro každý produkt. Při výdeji zásilky na výdejním místě bude ověřen věk zákazníka. 
* Tisk seznamu zásilek.
* Možnost změnit výdejní místo při úpravě objednávky.

### Vaši zákazníci uvidí ve Vašem obchodě dvě změny:

* Výběr výdejního místa v pokladně eshopu pomocí widgetu v6.
* Widget HD - nástroj, pomocí kterého mohou zákazníci před dokončením objednávky ověřit adresu doručení. Můžete si vybrat, zda má být ověření povinné, nepovinné nebo se nemá používat vůbec

# Instalace pluginu

Připravili jsme pro Vás stručný návod, ve kterém Vám ukážeme základní nastavení, která je třeba provést, než začnete pracovat s pluginem Zásilkovna. 

Pokud zatím nemáte nainstalovanou starší verzi pluginu, přejděte do správy svého obchodu. Plugin nainstalujte v sekci **pluginy**.  

Klikněte tedy na **Pluginy** a v následující nabídce vyberte **Instalace pluginů**. Na kartě **instalace pluginů** zadejte do vyhledávacího pole vpravo Packeta. Najděte plugin **Packeta** a klikněte na **Instalovat** a pak na **Aktivovat**. 

![0 1 instalace](https://user-images.githubusercontent.com/57401091/160993569-6e5cb86c-29cb-4564-ad1b-e0c15f75d468.png)

![0 2 aktivovat](https://user-images.githubusercontent.com/57401091/160993815-2c2963c0-8867-4b2a-8428-fbe91eba7179.png)

Po úspěšné instalaci pluginu se v seznamu záložek Woocommerce administrace objeví i záložka Zásilkovna, která obsahuje možnosti nastavení pluginu.

# Nastavení

Chcete-li začít plugin používat, musíte projít tímto nastavením:  
1. Nastavení dopravních zón ve WooCommerce
2. Nastavení sekce Produkty
3. Obecné nastavení pluginu Packeta
4. Provést aktualizaci a nastavení dopravců

## Nastavení dopravních zón ve WooCommerce

Nastavení našeho pluginu vyžaduje nastavení zón dopravy v sekci **WooCommerce**. Pro prvotní nastavení našeho pluginu je důležitá záložka **doprava** a kategorie **Zóny dopravy**.

* Tato záložka obsahuje výčet veškerých zón dopravy, ke kterým lze následně přiřadit přepravní metody, které v dané zóně mají být nabízeny. 
* Chcete-li v dané zóně dopravy použít dopravu Zásilkovna, je třeba tento způsob dopravy aktivovat.

Vyberte zónu dopravy a klikněte na **Upravit** pod ní.

![2 doprava zony](https://user-images.githubusercontent.com/57401091/160996614-0dfed70a-3c84-4b98-80e6-90bf4cfd7098.png)


Klikněte na **Přidat způsob dopravy**, zvolte **Packeta** a klikňete na **Přidat způsob dopravy**.  

V části **Způsoby dopravy** by tato metoda měla být automaticky povolena. Nastavení se automaticky uloží. 

Pokud povolena není, klikněte na **Povoleno** u dopravy **Packeta**. Je potřeba nastavení uložit kliknutím na **Uložit změny**.

![3 metoda prepravy](https://user-images.githubusercontent.com/57401091/160998476-892899fa-8432-4a70-893f-9ac8f0912b39.png)

Takto postupujte pro všechny zóny dopravy, pro které chcete povolit metodu dopravy Packeta.

## Nastavení sekce Produkty

Náš plugin Vám přidává možnost zaškrtnout u produktu v záložce **Zásilkovna** funkci **Ověření věku 18+**. V případě zásilky, která by obsahovala produkt s tímto parametrem zaškrtnutým, bude při předání zásilky příjemci vyžadováno ověření věku. Tuto funkci naleznete v sekci  Produkty, v podsekci Přehled produktů. Při vybraném produktu klikněte na tlačítko upravit. V následující kartě naleznete Data o produktu, kde je kategorie Zásilkovna. V té naleznete zmíněnou funkci Ověření věku 18+. 