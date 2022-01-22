The object that is used to store a horoscope is a Python dictionary, that has the following structure : <br>
p21.chart = {<br>
"pid":{
            "tags" : [P['Voc1_Cat'],P['Voc2_Cat'],P['Voc3_Cat']],
            "ck" : ck,
            "chartType" : p21.ChartType,
            "name": string_utils.shuffle(P['Name'][0:8])
        }
    }