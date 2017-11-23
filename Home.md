public void union(AbstractImage image1, AbstractImage image2) {
		Iterator <Node> it = this.iterator();
		Iterator <Node> it1 = image1.iterator();
		Iterator <Node> it2 = image2.iterator();
		it.clear();
		unionAux(it,it1,it2);
	}
	private static void unionAux(Iterator<Node> it,Iterator <Node> it1,Iterator <Node> it2) {
		int somme = it1.getValue().state + it2.getValue().state;
		if (!it1.isEmpty() || !it2.isEmpty()) {
			switch (somme) {
				case 1: // somme=1 ==> NI1=1 et NI2=0 ou NI1=0 et NI2=1
					if (it1.getValue().state == 1) {
						it.addValue(it1.getValue()); 
						break;
					}
					it.addValue(it2.getValue()); break;
				case 2: // somme=2 ==> NI1=1 et NI2=1 ou NI1=0 et NI2=2 ou NI1=2 et NI2=0
					if (it1.getValue().state == 0) {
						it.addValue(it1.getValue()); 
						break;
					}
					else if (it1.getValue().state ==2) {
						it.addValue(it2.getValue());
					}
					it.addValue(it1.getValue());
				case 3: // somme=3 ==> NI1=1 et NI2=2 ou NI1=2 et NI2=1
					if (it1.getValue().state == 1) {
						it.addValue(it1.getValue());
					}
					it.addValue(it2.getValue());
				case 4: // // somme=4 ==> NI1=2 et NI2=2
				default: 
					it.addValue(it1.getValue());		
			}
		
			it.goLeft();
			it1.goLeft();
			it2.goLeft();
			unionAux(it,it1,it2);
			it.goUp();
			it1.goUp();
			it2.goUp();
			it.goRight();
			it1.goRight();
			it2.goRight();
			unionAux(it,it1,it2);
			it.goUp();
			it1.goUp();
			it2.goUp();
		}
		if (it1.nodeType() == NodeType.SENTINEL && !it2.isEmpty()) {
				affectAux(it, it2);	
		}
			
		if (it2.nodeType() == NodeType.SENTINEL && !it1.isEmpty()) {
				affectAux(it, it1);	
		}	
	}