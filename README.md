# electronics
Pcb-ovi na robotu
Struktura:
	Svaki projekat treba da ima svoj zaseban folder u repou

## Motion board
	Ploča za upravljanje pogonom i skupljanje odometrijskih podataka.
	Implemenitra kolo za CAN komunikaciju.
## Actuator board
	Ploča za upravljanje mehanizmom i skupljanje podataka sa senzora.
	Projektovana je kao shield za Arduino koji omogućava kontrolu vakumskih pumpi, servo i step motora. 
	Ploča ima priključke za različite napone zbog različitih potreba za sve akutatore kojima treba da upravlja.