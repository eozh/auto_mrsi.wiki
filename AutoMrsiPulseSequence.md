# AUTO MRSI Pulse Sequence

While it is not possible to publish the entire pulse sequence, since it is based on the code, owned by the scanner manufacturer, this page describes the changes that need to be made to a pulse sequence in order to use automated prescription. While the code in the following examples has been written for GE 15.x platform, many of the routines, such as the ones for reading the prescription files, should be easy to adapt for other platforms. 

The following code requires extra 16 saturation pulses, named eosat1-eosat16, which are analogous to the graphically prescribed saturation pulses lrsat1-lrsat6 in the product pulse sequence. Similarly, opeosat mask defines a bit mask of enabled sat pulses and opeosatthick1, opeosatloc1, etc. define the thickness and positions of the additional sat bands. The data structures, containing the rotation matrices also need to be declared to accomodate the 16 additional sat pulses. 

## Loading External Press Box Prescription

### Control Variables (CVs)
    
    int read_box = 0 with {0, 1, 0, VIS,"Read PRESS box prescription from file", };
    

## Reading PRESS Box Prescription file
    
    if (read_box != FALSE){
    #ifdef PSD_HW
    		read_box_parameters("/<path on the scanner>/press_box.dat"); 
    #else 
    		read_box_parameters("./data/press_box.dat"); 
    #endif
    }
    
    
    /** reads box parameters from file and sets all necessary parameters*/
    STATUS read_box_parameters(char * filename){
    	printf("read_box: %s\n",filename);
    	FILE * fp;
    	fp = fopen(filename,"r");
    	if(fp == NULL){
    		printf("EO: cannot open %s\n", filename); fflush(stdout);
    		epic_error(use_ermes, failstr, EM_PSD_SUPPORT_FAILURE, EE_ARGS(1),
    			STRING_ARG, "cannot open press box prescription file");
    		return FAILURE; 
    	} 
    	
    	int success = 1;
    	int returnValue = 0;
    
    	float loc_l, loc_p, loc_s, len_x, len_y, len_z, alpha, beta, gamma;
    
    	returnValue = fscanf(fp, "%f %f %f", &loc_l, &loc_p, &loc_s);
    	success = success && (returnValue == 3);
    
    	returnValue = fscanf(fp, "%f %f %f", &len_x, &len_y, &len_z);
    	success = success && (returnValue == 3);
    
    	returnValue = fscanf(fp, "%f %f %f", &alpha, &beta, &gamma);
    	success = success && (returnValue == 3);
    
    	fclose(fp);
    
    	printf("EO: loc_l = %f, loc_p = %f, loc_s = %f\n", loc_l, loc_p, loc_s);
    	printf("EO: len_x = %f, len_y = %f, len_z = %f\n", len_x, len_y, len_z);
    	printf("EO: alpha = %f, beta = %f,  gamma = %f\n", alpha, beta,  gamma);
    	printf("EO: success = %d\n", success);
    
    	if(!success){
    		printf("EO: error reading %s\n", filename); fflush(stdout);
    		epic_error(use_ermes, failstr, EM_PSD_SUPPORT_FAILURE, EE_ARGS(1),
    			STRING_ARG, "error reading press box prescription file");
    		return FAILURE; 
    	} 
    
    	/* set the box size */
    	setexist(oplenrl, PSD_ON); cvunlock(oplenrl);
    	setexist(oplenap, PSD_ON); cvunlock(oplenap);
    	setexist(oplensi, PSD_ON); cvunlock(oplensi);
    	oplenrl = len_x;
    	oplenap = len_y;
    	oplensi = len_z;
    
    
    	/* set the rotation matrix */
    	opplane = PSD_OBL;
    	setexist(opplane, PSD_ON); cvunlock(opplane);
    	setexist(opobplane, PSD_ON); cvunlock(opobplane);
    
    	short oblpln = PSD_AXIAL;
    
    	/* the rest taken from myscan3d */
    	setexist(oprlcsiis, PSD_ON); cvunlock(oprlcsiis);
    	setexist(opapcsiis, PSD_ON); cvunlock(opapcsiis);
    	setexist(opsicsiis, PSD_ON); cvunlock(opsicsiis);
    
    	scan_info[0].oprot[0] = ((cos(gamma) * cos(beta)
    								* (float)max_pg_iamp));
    	scan_info[0].oprot[1] = ((cos(gamma) * sin(beta) * sin(alpha)
    								- sin(gamma) * cos(alpha))
    								* (float)max_pg_iamp);
    	scan_info[0].oprot[2] = ((cos(gamma) * sin(beta) * cos(alpha)
    								+ sin(gamma) * sin(alpha))
    								* (float)max_pg_iamp);
    	scan_info[0].oprot[3] = ((sin(gamma) * cos(beta))
    								* (float)max_pg_iamp);
    	scan_info[0].oprot[4] = ((sin(gamma) * sin(beta) * sin(alpha)
    								+ cos(gamma) * cos(alpha))
    								* (float)max_pg_iamp);
    	scan_info[0].oprot[5] = ((sin(gamma) * sin(beta) * cos(alpha)
    								- cos(gamma) * sin(alpha))
    								* (float)max_pg_iamp);
    	scan_info[0].oprot[6] = ((-sin(beta)) * (float)max_pg_iamp);
    	scan_info[0].oprot[7] = ((cos(beta) * sin(alpha))
    								* (float)max_pg_iamp);
    	scan_info[0].oprot[8] = ((cos(beta) * cos(alpha))
    								* (float)max_pg_iamp);
    
    	if( (abs((float)scan_info[0].oprot[0])
    			>= abs((float)scan_info[0].oprot[1]))
    		&&  (abs((float)scan_info[0].oprot[0])
    				>= abs((float)scan_info[0].oprot[2]))) {
    		oblpln = PSD_AXIAL;
    	}
    	else if( (abs((float)scan_info[0].oprot[1])
    				> abs((float)scan_info[0].oprot[0]))
    				&&  (abs((float)scan_info[0].oprot[1])
    					>= abs((float)scan_info[0].oprot[2]))) {
    		oblpln = PSD_SAG;
    	}
    	else if( (abs((float)scan_info[0].oprot[2])
    				> abs((float)scan_info[0].oprot[0]))
    				&&  (abs((float)scan_info[0].oprot[2])
    					> abs((float)scan_info[0].oprot[1]))) {
    		oblpln = PSD_COR;
    	}
    	opobplane = oblpln;
    	switch (exist(opobplane)) {
    	case PSD_AXIAL:
    		if(!opspf) {
    			opapcsiis = 2;
    			oprlcsiis = 1;
    		} else {
    			opapcsiis = 1;
    			oprlcsiis = 2;
    		}
    		opsicsiis = 3;
    		break;
    	case PSD_SAG:
    		if(!opspf) {
    			opapcsiis = 2;
    			opsicsiis = 1;
    		} else {
    			opapcsiis = 1;
    			opsicsiis = 2;
    		}
    		oprlcsiis = 3;
    		break;
    	case PSD_COR:
    		if(!opspf) {
    			oprlcsiis = 2;
    			opsicsiis = 1;
    		} else {
    			opapcsiis = 1;
    			opsicsiis = 2;
    		}
    		opapcsiis = 3;
    		break;
    	}
    
    	/* set the box center. at the end, since we need rot. matrix already set */
    	setexist(oplocrl, PSD_ON); cvunlock(oplocrl);
    	setexist(oplocap, PSD_ON); cvunlock(oplocap);
    	setexist(oplocsi, PSD_ON); cvunlock(oplocsi);
    	setexist(piscancenter, PSD_ON); cvunlock(piscancenter);
    
    	oplocrl  = -loc_l;
    	oplocap = -loc_p;
    	/* oplocsi  = loc_s + neg_scctr*piscancenter; / takes into account table position */
    	/* try modifying piscancenter and see if it makes the 
    	   table move
    	 */
    	oplocsi = 0;
    	float old_piscancenter = piscancenter; 
    	piscancenter = - neg_scctr * loc_s;
    
    	/* inlining from the same file. I need xloc and yloc for phase offsets... */
    @inline SpectroCommon.e rotate
    
    	scan_info[0].oprloc    = xloc;
    	scan_info[0].opphasoff = yloc;
    
    	/* fix locations of graphic sat bands after moving the table */
    
    	if ((opexsatmask & PSD_EXPLICIT_1) != 0) {
    		setexist(opexsatloc1, PSD_ON); cvunlock(opexsatloc1);
    		float cos_b = (float)(sat_info[0][8])/32767.;
    		opexsatloc1 += ( - cos_b*neg_scctr*old_piscancenter + cos_b*neg_scctr*piscancenter );
    	}
    	if ((opexsatmask & PSD_EXPLICIT_2) != 0) {
    		setexist(opexsatloc2, PSD_ON);  cvunlock(opexsatloc2);
    		float cos_b = (float)(sat_info[1][8])/32767.;
    		opexsatloc2 += ( - cos_b*neg_scctr*old_piscancenter + cos_b*neg_scctr*piscancenter );
    	}
    	if ((opexsatmask & PSD_EXPLICIT_3) != 0) {
    		setexist(opexsatloc3, PSD_ON); cvunlock(opexsatloc3);
    		float cos_b = (float)(sat_info[2][8])/32767.;
    		opexsatloc3 += ( - cos_b*neg_scctr*old_piscancenter + cos_b*neg_scctr*piscancenter );
    	}
    	if ((opexsatmask & PSD_EXPLICIT_4) != 0) {
    		setexist(opexsatloc4, PSD_ON); cvunlock(opexsatloc4);
    		float cos_b = (float)(sat_info[3][8])/32767.;
    		opexsatloc4 += ( - cos_b*neg_scctr*old_piscancenter + cos_b*neg_scctr*piscancenter );
    	}
    	if ((opexsatmask & PSD_EXPLICIT_5) != 0) {
    		setexist(opexsatloc5, PSD_ON); cvunlock(opexsatloc5);
    		float cos_b = (float)(sat_info[4][8])/32767.;
    		opexsatloc5 += ( - cos_b*neg_scctr*old_piscancenter + cos_b*neg_scctr*piscancenter );
    	}
    	if ((opexsatmask & PSD_EXPLICIT_6) != 0) {
    		setexist(opexsatloc6, PSD_ON); cvunlock(opexsatloc6);
    		float cos_b = (float)(sat_info[5][8])/32767.;
    		opexsatloc6 += ( - cos_b*neg_scctr*old_piscancenter + cos_b*neg_scctr*piscancenter );
    	}
    
    	return success;
    }
    

## Loading External Sat Bands

### CVs
    
    int read_sats = 0 with {0, 1, 0, VIS, "whether to read graphic sat prescription from file", };
    

### Reading Sat Band Data
    
    if(read_sats){
    
    	/* open file */
    	FILE * fp;
    	/* read sat band location */
    #ifdef PSD_HW
    		fp = fopen("/<path on the scanner>/sat_bands.dat","r");
    #else 
    		fp = fopen("./data/sat_bands.dat","r");
    #endif
    	if(fp == NULL){
    		printf("EO: cannot open sat_bands.dat\n"); fflush(stdout);
    		epic_error(use_ermes, failstr, EM_PSD_SUPPORT_FAILURE, EE_ARGS(1),
    				   STRING_ARG, "cannot open sat_bands.dat"); 
    	} else {
    		int success = 1;
    		/*fprintf(lf, "EO: reading sat band data from file\n"); fflush(lf);*/
    		setexist(opsat, PSD_ON);
    		cvunlock(opsat);
    		opsat = PSD_ON;
    
    		int returnValue;
    		int nBands = 0;
    		
    		returnValue = fscanf(fp, "%d", &nBands);
    		success = success && (returnValue > 0);
    		
    		if(nBands > 16 - used_eo_bands){
    			printf("EO: too many bands prescribed\n"); fflush(stdout);
    			epic_error(use_ermes, failstr, EM_PSD_SUPPORT_FAILURE, EE_ARGS(1),
    					   STRING_ARG, "too many bands prescribed");
    		}            
    		
    		/* read_sat_band_data modifies opeosatmask implicitly */
    		if(nBands >=  1-used_eo_bands && used_eo_bands <  1) success = success && read_sat_band_data(fp, PSD_EXPLICIT_1,  &opeosatloc1,  &opeosathick1,  &opeosat_cm_width1,  sat_info[6]); 
    		if(nBands >=  2-used_eo_bands && used_eo_bands <  2) success = success && read_sat_band_data(fp, PSD_EXPLICIT_2,  &opeosatloc2,  &opeosathick2,  &opeosat_cm_width2,  sat_info[7]); 
    		if(nBands >=  3-used_eo_bands && used_eo_bands <  3) success = success && read_sat_band_data(fp, PSD_EXPLICIT_3,  &opeosatloc3,  &opeosathick3,  &opeosat_cm_width3,  sat_info[8]); 
    		if(nBands >=  4-used_eo_bands && used_eo_bands <  4) success = success && read_sat_band_data(fp, PSD_EXPLICIT_4,  &opeosatloc4,  &opeosathick4,  &opeosat_cm_width4,  sat_info[9]); 
    		if(nBands >=  5-used_eo_bands && used_eo_bands <  5) success = success && read_sat_band_data(fp, PSD_EXPLICIT_5,  &opeosatloc5,  &opeosathick5,  &opeosat_cm_width5,  sat_info[10]);
    		if(nBands >=  6-used_eo_bands && used_eo_bands <  6) success = success && read_sat_band_data(fp, PSD_EXPLICIT_6,  &opeosatloc6,  &opeosathick6,  &opeosat_cm_width6,  sat_info[11]);
    		if(nBands >=  7-used_eo_bands && used_eo_bands <  7) success = success && read_sat_band_data(fp, PSD_EXPLICIT_7,  &opeosatloc7,  &opeosathick7,  &opeosat_cm_width7,  sat_info[12]);
    		if(nBands >=  8-used_eo_bands && used_eo_bands <  8) success = success && read_sat_band_data(fp, PSD_EXPLICIT_8,  &opeosatloc8,  &opeosathick8,  &opeosat_cm_width8,  sat_info[13]);
    		if(nBands >=  9-used_eo_bands && used_eo_bands <  9) success = success && read_sat_band_data(fp, PSD_EXPLICIT_9,  &opeosatloc9,  &opeosathick9,  &opeosat_cm_width9,  sat_info[14]);
    		if(nBands >= 10-used_eo_bands && used_eo_bands < 10) success = success && read_sat_band_data(fp, PSD_EXPLICIT_10, &opeosatloc10, &opeosathick10, &opeosat_cm_width10, sat_info[15]);
    		if(nBands >= 11-used_eo_bands && used_eo_bands < 11) success = success && read_sat_band_data(fp, PSD_EXPLICIT_11, &opeosatloc11, &opeosathick11, &opeosat_cm_width11, sat_info[16]);
    		if(nBands >= 12-used_eo_bands && used_eo_bands < 12) success = success && read_sat_band_data(fp, PSD_EXPLICIT_12, &opeosatloc12, &opeosathick12, &opeosat_cm_width12, sat_info[17]);
    		if(nBands >= 13-used_eo_bands && used_eo_bands < 13) success = success && read_sat_band_data(fp, PSD_EXPLICIT_13, &opeosatloc13, &opeosathick13, &opeosat_cm_width13, sat_info[18]);
    		if(nBands >= 14-used_eo_bands && used_eo_bands < 14) success = success && read_sat_band_data(fp, PSD_EXPLICIT_14, &opeosatloc14, &opeosathick14, &opeosat_cm_width14, sat_info[19]);
    		if(nBands >= 15-used_eo_bands && used_eo_bands < 15) success = success && read_sat_band_data(fp, PSD_EXPLICIT_15, &opeosatloc15, &opeosathick15, &opeosat_cm_width15, sat_info[20]);
    		if(nBands >= 16-used_eo_bands && used_eo_bands < 16) success = success && read_sat_band_data(fp, PSD_EXPLICIT_16, &opeosatloc16, &opeosathick16, &opeosat_cm_width16, sat_info[21]);
    						
    		if(!success){
    			/* at least one fread returned 0*/
    			printf("EO: error reading sat_bands.dat\n"); fflush(stdout);
    			epic_error(use_ermes, failstr, EM_PSD_SUPPORT_FAILURE, EE_ARGS(1),
    					   STRING_ARG, "error reading sat_bands.dat"); fflush(stdout);
    		}
    		
    		/* close file */
    		fclose(fp);
    	}        
    }
    

### Reading One Sat Band From File
    
    int read_sat_band_data(FILE* fp, int mask, float * loc, float * thickness, float * cm_width, int matrix[9]){
    	int success = 1;
    	int returnValue = 0;
    	int i = 0;
    
    	/* update opeosatmask */
    	int temp = 0;
    	temp = opeosatmask | mask;
    	opeosatmask = temp;
    
    	/* alpha, beta, distance, thickness */
    	float a = 0, b = 0, d = 0, t = 0, w = 0;
    	returnValue = fscanf(fp, "%f %f %f %f %f", &a, &b, &d, &t, &w);
    	success = success && (returnValue == 5);
    	
    	/* correct alpha for LPS->RAS transformation */
    	a = a + PI;
    
    	/* distance is read in patient coordinates */
    	/* need to correct it to magnet coordinates */
    	/* better to use piscancenter, since the fov center may not be the same as magnet isocenter */
    	*loc = d + cos(b)*neg_scctr*piscancenter;
    	*thickness = t;
    	*cm_width = w;
    	
    	/* calculate sat band rotation matrix */
    	matrix[0] = (int)(cos(a)*cos(b)*32767);  matrix[1] = (int)(-sin(a)*32767);  matrix[2] = (int)(cos(a)*sin(b)*32767); 
    	matrix[3] = (int)(sin(a)*cos(b)*32767);  matrix[4] = (int)(cos(a)*32767);   matrix[5] = (int)(sin(a)*sin(b)*32767); 
    	matrix[6] = (int)(-sin(b)*32767);        matrix[7] = 0;                     matrix[8] = (int)(cos(b)*32767); 
    
    	return success;
    }
    

## Dualband Sat Bands

### CVs
    
    float opeosat_cm_width1 = 0 with {
    	0,
    	1000,
    	0,
    	VIS,
    	"Cosine modulation width for EO Sat 1 (0 = no cos. mod.)",
    	""
    };
    . . .
    
    int freq_cosmod_eosat1 = 0 with {0, ,0, VIS, "frequency of cosine wave for modulation", };
    . . .
    

### Applying Cosine Modulation to One Sat Pulse
    
    if (freq_cosmod_eosat1 != 0)
    {
    	/* allocate memory */
    	temp_wave = (short *) AllocNode(res_eosat1 * sizeof(short));
    
    	/* reload waveform from disk */
    	uextwave(temp_wave,res_eosat1,fileloc_eosat1);
    	
    	/* multiply by cosine wave */    
    	cos_mod (temp_wave, freq_cosmod_eosat1, pw_eosat1, res_eosat1);
    	
    	/* store waveform in pulse generator*/
    	movewaveimm(temp_wave,&eosat1,0,res_eosat1,TOHARDWARE);
    	
    	/* free memory */
    	FreeNode(temp_wave);
    }
    
    short *temp_wave; /* temporary waveform for use when multiplying by cosine */
    
    void cos_mod (short *waveform, int freq, float pulsewidth, int length)
    {
    	int i;
    	float coswaveout;
    	float step = 1/((float)length);
    	float tbw = freq * (pulsewidth/1000000); /* time bandwidth */
    	float t = 0;
    	
    	for (i=0; i<length; i++)
    	{
    		 coswaveout = cos(2*PI*tbw*t);
    		 waveform[i] = (short) ( coswaveout * waveform[i] ) & 0xfffe;
    		 t = t + step;
    	}
    	waveform[length-1]+=1; /* if the last one is not odd - 
    							  it screws up the rest of the pulses */
    }
    

### Scale the width of Dualband Pulses
    
    if(opeosat_cm_width1  != 0) *(rfpulse[RF_EOSAT1_SLOT ].pw) = pw_rflrsat * 2;
    if(opeosat_cm_width1  != 0) rfpulse[RF_EOSAT1_SLOT ].nom_pw = nom_pw_rflrsat * 2;
    if(opeosat_cm_width1 != 0)  pw_omegaeosat1  = pw_rflrsat * 2;
    if(opeosat_cm_width1 != 0)  pw_thetaeosat1  = pw_rflrsat * 2;
    if(opeosat_cm_width1 != 0)  pw_gzseosat1  = pw_rflrsat * 2;
    if(opeosat_cm_width1  != 0) rfpulse[RF_EOSAT1_SLOT ].nom_bw = nom_bw_rflrsat / 2;
    . . .
    

### Calculate the Modulation Frequency
    
    freq_cosmod_eosat1  = (rfpulse[RF_EOSAT1_SLOT ].nom_bw * ((opeosat_cm_width1 / 2.0) / opeosathick1));
    

## Octagonal Sat Band Configuration

### CVs
    
    int oct_sats = 0 with {0, 1, 0, VIS, "add octagonal sats around box", };
    

### Adding Sat Bands in Octagonal Configuration
    
    if(oct_sats){
    
    	/*
    	let's calculate the directions.
    	
    	the main orientation matrix has the form of 
    		Xl Yl Zl
    		Xp Yp Zp
    		Xs Ys Zs
    		
    	So, the X vector will be (0, 3, 6), Y - (1, 4, 7) and Z - (2, 5, 8)
    	
    	diagonals: Y*oplenrl +- X*oplenap
    	
    	signs DO matter!
    			
    	 */
    	float X[3], Y[3], Z[3], D1[3], D2[3];
    	
    	X[0] = -scan_info[0].oprot[0];
    	X[1] = -scan_info[0].oprot[3];
    	X[2] = scan_info[0].oprot[6];
    
    	Y[0] = -scan_info[0].oprot[1];
    	Y[1] = -scan_info[0].oprot[4];
    	Y[2] = scan_info[0].oprot[7];
    
    	Z[0] = -scan_info[0].oprot[2];
    	Z[1] = -scan_info[0].oprot[5];
    	Z[2] = scan_info[0].oprot[8];
    	
    	D1[0] = Y[0]*oplenrl + X[0]*oplenap;
    	D1[1] = Y[1]*oplenrl + X[1]*oplenap;
    	D1[2] = Y[2]*oplenrl + X[2]*oplenap;
    
    	D2[0] = Y[0]*oplenrl - X[0]*oplenap;
    	D2[1] = Y[1]*oplenrl - X[1]*oplenap;
    	D2[2] = Y[2]*oplenrl - X[2]*oplenap;
    	
    
    	int success = 1;
    	setexist(opsat, PSD_ON);
    	cvunlock(opsat);
    	opsat = PSD_ON;
    	
    	float t = 40; /*  thickness */
    
    	/* one cm sat band for top and bottom bands */
    	success = success && calc_sat_band(Z[0], Z[1], Z[2], -oplocrl, -oplocap, oplocsi - neg_scctr*piscancenter, t, oplensi+t, 
    		PSD_EXPLICIT_1, &opeosatloc1, &opeosathick1, &opeosat_cm_width1, sat_info[6]);
    	/* axial bands */
    	/* front-back */
    	success = success && calc_sat_band(Y[0], Y[1], Y[2], -oplocrl, -oplocap, oplocsi - neg_scctr*piscancenter, t, oplenap+t, 
    		PSD_EXPLICIT_3, &opeosatloc3, &opeosathick3, &opeosat_cm_width3, sat_info[8]);
    	
    	/* left-right */
    	success = success && calc_sat_band(X[0], X[1], X[2], -oplocrl, -oplocap, oplocsi - neg_scctr*piscancenter, t, oplenrl+t, 
    		PSD_EXPLICIT_4, &opeosatloc4, &opeosathick4, &opeosat_cm_width4, sat_info[9]);
    
    	/* diagonals */
    	/* for direction order of dimensions is swapped because we are talking about a normal */
    	success = success && calc_sat_band(D1[0],  D1[1], D1[2], -oplocrl, -oplocap, oplocsi - neg_scctr*piscancenter, t, (oplenrl+oplenap)/2+t, 
    		PSD_EXPLICIT_5, &opeosatloc5, &opeosathick5, &opeosat_cm_width5, sat_info[10]);
    	success = success && calc_sat_band(D2[0],  D2[1], D2[2], -oplocrl, -oplocap, oplocsi - neg_scctr*piscancenter, t, (oplenrl+oplenap)/2+t, 
    		PSD_EXPLICIT_6, &opeosatloc6, &opeosathick6, &opeosat_cm_width6, sat_info[11]);
    
    					
    	if(!success){
    		/* at least one fread returned 0*/
    		printf("EO: error prescribing octagonal bands\n"); fflush(stdout);
    		epic_error(use_ermes, failstr, EM_PSD_SUPPORT_FAILURE, EE_ARGS(1),
    				   STRING_ARG, "error prescribing octagonal bands"); fflush(stdout);
    	}
    	
    	used_eo_bands = 6;
    
    }
    

### Calculating Parameters For a Pair of Parallel Sat Bands
    
    /** calculates the parameters of a sat band, with a given normal that goes through a given point
      * for cosine modulation - just passes the cm width parameter
      * modifies opeosatmask implicitly */
    int calc_sat_band(float a, float b, float c, 
    					   float x, float y, float z, 
    					   float t, float w, 
    					   int mask, float * loc, float * thickness, float * cm_width, int matrix[9]){
    	int success = 1;
    	int returnValue = 0;
    	int i = 0;
    
    	/* update opeosatmask */
    	int temp = 0;
    	temp = opeosatmask | mask;
    	opeosatmask = temp;
    
    	/* alpha, beta, distance, thickness */
    	float alpha = 0, beta = 0, d = 0;
    
    	/* normalize the vector */
    	float length = sqrt(a*a + b*b + c*c);
    	a = a/length;
    	b = b/length;
    	c = c/length;
    	
    	/* calculate the distance */
    	d = (a*x + b*y + c*z);
    	
    	/* calculate the angles */
    	alpha = atan2(b, a);
    	beta  = atan2(sqrt(a*a+b*b), c);
    	
    	/* correct alpha for LPS->RAS transformation */
    	alpha = alpha + PI;
    
    	/* distance is read in patient coordinates */
    	/* need to correct it to magnet coordinates */
    	/* opuser13 - table position */
    	/* *loc = d - cos(beta)*opuser13; */
    	*loc = d + cos(beta)*neg_scctr*piscancenter;
    
    	*thickness = t;
    	*cm_width = w;
    	
    	/* calculate sat band rotation matrix */
    	matrix[0] = (int)(cos(alpha)*cos(beta)*32767);  matrix[1] = (int)(-sin(alpha)*32767);  matrix[2] = (int)(cos(alpha)*sin(beta)*32767); 
    	matrix[3] = (int)(sin(alpha)*cos(beta)*32767);  matrix[4] = (int)(cos(alpha)*32767);   matrix[5] = (int)(sin(alpha)*sin(beta)*32767); 
    	matrix[6] = (int)(-sin(beta)*32767);            matrix[7] = 0;                         matrix[8] = (int)(cos(beta)*32767); 
       
    	return success;
    }
    
