HSLへの変換式				
				
	色相(H)			
		Rmax：		
			H = (BitMax / 6) * ((G - B) / (MAX - MIN))	
				
		Gmax：		
			H =  (BitMax / 6) * ((B - R) / (MAX - MIN)) + (BitMax / 6) * 2	
				
		Bmax：		
			H =  (BitMax / 6) * ((R - G) / (MAX - MIN)) +(BitMax / 6) * 4	
				
		H < 0：		
			H = H + BitMax	
				
	彩度(S)			
		収束値		
			3値が等しい状態を0%として、再度上昇に合わせて均等に広がっていき、どれかが	
			0もしくはBitMaxに到達した時点で100%となる	
			彩度0%の値は最も遠い値の最大値と最小値から求める	
				
			CNT = (最大値 - 最小値) / 2	
				
		変動幅：		
			彩度100%までの差	
				
			CNT > BitMax / 2：	
				変動幅 = CNT
				
			CNT <= BitMax / 2：	
				変動幅 = 255 - CNT
				
		彩度：		
			あとは彩度0%～100%の中で3値の最大値または最小値が何%の位置なのかを求める	
			CNTがBitMax / 2未満の場合、最小値の方が(255-最大値)より小さいため最小値を基準に求める	
			CNTがBitMax / 2以上の場合、255-最大値の方が最小値より小さいため最小値を基準に求める	
				
			CNT <  (BitMax / 2)：	
				BitMax * (((MAX + MIN) / 2) - MIN )/ (MAX + MIN) / 2
				↓
				BitMax * (MAX - MIN) / (MAX + MIN)
				
			CNT >= (BitMax / 2)：	
				BitMax * ((MAX - (MAX + MIN) / 2)) / (BitMax - (MAX + MIN) / 2))
				↓
				BitMax * ((MAX - MIN) / (2BitMax - MAX - MIN))
				
	明度(L)			
		彩度(S)を求める際に使用した収束値が明度		
				
				
		文字の説明		
			H：色相	
			R：R値	
			G：G値	
			B：B値	
			Rmax：Rが最大値	
			Gmax：Gが最大値	
			Bmax：Bが最大値	
			MAX：最大値	
			MIN：最小値	
			CNT：収束値(彩度0%)	
			BitMax：最大パターン数	
演習：				
	200,100,10			
	H = (256 / 6) * ((G - B) / (MAX - MIN))			
				
		  (256 / 6) * ((100 - 10) / (200 - 10))		
	=	121		
				
		(200 + 10) / 2		
	=	105		
				
		255 * ((105 - 10) / 105)		
	=	231		
				
		105		
				
	A	20,105,231		
				
	50,100,40			
	H =  (BitMax / 6) * ((B - R) / (MAX - MIN)) + (BitMax / 6) * 2			
				
		(256 / 6) * ((40 - 50) / (100 - 40)) + (256 / 6) * 2		
	=	78.22222		
				
		(100 + 40) / 2		
	=	70		
		70 - 40 / 70		
	=	109		

RGBへの変換式									
									
	色相：								
		Rmax：							
			H = (BitMax / 6) * ((G - B) / (MAX - MIN))						
		Gmax：							
			H =  (BitMax / 6) * ((B - R) / (MAX - MIN)) + (BitMax / 6) * 2						
		Bmax：							
			H =  (BitMax / 6) * ((R - G) / (MAX - MIN)) +(BitMax / 6) * 4						
		H < 0：							
			H = H + BitMax						
									
	彩度：								
		CNT = (MAX + MIN) / 2							
		CNT <  (BitMax / 2)：							
			BitMax * (MAX - MIN) / (MAX + MIN)						
		CNT >= (BitMax / 2)：							
			BitMax * ((MAX - MIN) / (2BitMax - MAX - MIN))						
									
	100,150,100								
		(MAX + MIN) / 2 = 100							
		MAX + MIN = 200							
									
		BitMax * (MAX + MIN - 2MIN) / (MAX + MIN)							
									
		256 * ((200 - 2MIN) / 200) = 150							
									
		256 * (200 - 2MIN) = 30000							
									
		MIN = (30000 / 256 - 200) / -2							
									
		MIN = 41							
									
		MAX = 159							
									
		B = ((H - (255 / 3)) ÷ (255 / 6)) × (MAX - MIN) + MIN							
									
	Minの求めかた								
		明度 <  (BitMax / 2)：							
			L - (S * L  / BitMax)						
									
		明度 >= (BitMax / 2)：							
									
			L + (S * L / BitMax) - S						
									
	Maxの求め方								
		2L - MIN							
									
		明度 <  (BitMax / 2)：							
			L + (S * L  / BitMax)						
									
		明度 >= (BitMax / 2)：							
			L - (S * L / BitMax) + S						
									
	RGBの求め方								
		0 >= H > (BitMax - 1) / 6							
			R = MAX						
			G = (H ÷ (BitMax / 6)) × (MAX - MIN) + MIN						
			B = MIN						
									
		 (BitMax - 1) / 6 >= H > ((BitMax - 1) / 6 ) * 2							
			R = (((((BitMax - 1) / 6 ) * 2) - H) ÷ (BitMax / 6)) × (MAX - MIN) + MIN						
			G = MAX						
			B = MIN						
									
		 ((BitMax - 1) / 6 ) * 2 >= H > ((BitMax - 1) / 6 ) * 3							
			R = MIN						
			G = MAX						
			B = ((H - (((BitMax - 1) / 6 ) * 3)) ÷ (BitMax / 6)) × (MAX - MIN) + MIN						
									
		 ((BitMax - 1) / 6 ) * 3 >= H > ((BitMax - 1) / 6 ) * 4							
			R = MIN						
			G = (((((BitMax - 1) / 6 ) * 4) - H) ÷ (BitMax / 6)) × (MAX - MIN) + MIN						
			B = MAX						
									
		 ((BitMax - 1) / 6 ) * 4 >= H > ((BitMax - 1) / 6 ) * 5							
			R = ((H - (((BitMax - 1) / 6 ) * 4)) ÷ (BitMax / 6)) × (MAX - MIN) + MIN						
			G = MIN						
			B = MAX						
									
		 ((BitMax - 1) / 6 ) * 5 >= H > BitMax							
			R = MAX						
			G = MIN						
			B = ((BitMax - H) ÷ (BitMax / 6)) × (MAX - MIN) + MIN


明度	63												127												180										
	"　色相
彩度"	25	50	75	100	127	155	180	205	230	255		"　色相
彩度"	25	50	75	100	127	155	180	205	230	255		"　色相
彩度"	25	50	75	100	127	155	180	205	230	255
	32												32												32										
	64												64												64										
	96												96												96										
	127												127												127										
	159												159												159										
	191												191												191										
	223												223												223										
	255												255												255										
																																			
色相,彩度	0,0																																		
	明度	0	17	34	51	68	85	102	119	136	153	170	187	204	221	238	255																		
