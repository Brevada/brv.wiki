### Algorithms

	private static function biased_mean($data, $default = 0, $factor = 1)
	{
		if(empty($data)){ return $default; }

		$sigma = self::std_deviation($data);
		$mean = self::mean($data);
		
		$filtered = array();
		foreach($data as $datum){
			if(!($mean - ($sigma*$factor) <= $data && $mean + ($sigma*$factor) >= $data)){
				$filtered[] = $datum;
			}
		}
		
		if(empty($filtered)){ return $default; }
		
		return 0.3*$mean + 0.7*self::mean($filtered);
	}
