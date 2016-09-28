1.空间分配担保
每次survivor和eden 有一批太大，放不下suivivor，会使得old区进行担保，这个时候根据之前的一些数据，进行判断空间够不够，如果不够就进行full gc 腾出空间