First function definition:
TimingSetup[] getLightTimingSetup();
TimingInfo[] getLightTimingInfo();
TimingSetup{int:outputIndex,int:fadingDuration,int:maxIntensity,string:startTime,string:endTime}
TimingInfo{int:outputIndex,string:startTime,string:endTime,int:intensity}

TemperatureInfo[] getTemperatureInfo();
setTemperatureSensorName(TemperatureInfo);
TemperatureInfo{string:name,int:value,int:index}

WeatherSetup[] getWeatherSetup();
WeatherInfo[] getWeatherInfo();
WeatherSetup{int:outputIndex,int:cloudChance,int:cloudDuration,int:lightningChance,int:lightningDuration}
WeatherInfo{int:outputIndex,int:status,string:endTime,string:nextEventTime}

