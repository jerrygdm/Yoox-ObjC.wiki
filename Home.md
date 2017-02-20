Yoox - Objective-c, MVC classico

In questo approccio viene utilizzato il classico MVC consigliato da Apple per le applicazioni iOS. Purtroppo spesso questo pattern ha parecchi problemi se utilizzato male e può generare dei controller sovraffollati.

Un modo per evitare ciò è estrapolare il dataSource e delegate della CollectionView o TableView in una classe separata, ciò non è stato fatto per motivi di tempo ma è un approccio assolutamente consigliato.

La generazione dell'url è stata effettuata con un approccio TDD in quanto velocemente realizzabile in modo da avere la garanzia del funzionamento al primo colpo. Il test è all'interno del target di test.

Viene utilizzata una sottoclasse di UIStoryBoard per far si che si possa fare un dependency injection di servizi, dati o altro necessarie al controller successivo che verrà stanziato.

Il layer di rete è composto da:
- un Content Provider 
- un Data Retriever
- uno o più Parsers.
il data Provider tramite uno specifico Content Provider che acquisirà i dati dalla rete darà in gestione al parser il compito di trasformare i dati negli oggetti desiderati e ritornarli al chiamante con l'aiuto di un wrapper (Exeptional) in modo da avere sempre un'unica interfaccia.

Il tutto è veicolato da protocolli per poter sostituire gli oggetti facilmente anche in fase di test.

In conclusione l'infinite scrolling è gestito tramite una category su una scrollView.

