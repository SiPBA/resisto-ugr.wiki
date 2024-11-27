# RESISTO-UGR: 

### Funder: [Red.es](http://red.es/)
### Number: 2021/C005/00144188
### Title: Proyectos de investigación y desarrollo en Inteligencia Artificial y otras tecnologías digitales y su integración en las cadenas de valor.
### URL: [https://sede.red.gob.es/es/procedimientos/convocatoria-de-ayudas-2021-destinadas-proyectos-de-investigacion-y-desarrollo-en](https://urldefense.com/v3/__https://sede.red.gob.es/es/procedimientos/convocatoria-de-ayudas-2021-destinadas-proyectos-de-investigacion-y-desarrollo-en__;!!D9dNQwwGXtA!XQzofPBKyWnm9jQvqVaFxGwtmbx96pZRrvMNnoeviwDWkx0fL9e2bcOgOgUsITohK4t8FoJdz483oGc$)

## Description:

This repository contains all the code for the thermal anomaly detection system of the RESISTO project developed by the SIPBA group at the University of Granada. Additionally, it includes supplementary materials, such as a synthetic database from the year 2022 and the results of the image analysis recorded by the thermal cameras for various transformer stations.

## System Features:

Below are some features of the prediction and alarm detection system.

### Predictive Model:
* **Autoregressive and adaptive model**. We retrain it frequently (every hour). This does not significantly increase computational load, but it generates much more accurate predictions by incorporating new temperature data into the model. Therefore, our predictions are also for the next hour.
* In the training phase, we use a function to **remove spikes from the training data**. If the temperature between one sample and the next exceeds a certain threshold (10º), we replace it with the previous sample’s value.
A **smoothing function with a sliding window** is also applied to the training data, with a window size of approximately 2% of the training dataset.
* It is important to note that **all the preprocessing described above is done on the training data** to train the models with more generalized signals (duck curve shape) and not with instantaneous point-to-point variations. The actual temperature data recorded by the cameras, which are used to generate alarms, are not modified.
* If, despite the previous techniques, the training data are not optimal (lack of data due to disconnections or acquisition failures of the cameras) and the model generates an unstable prediction vector (predictions trending toward infinity), we discard them and inform that there are no predictions for the next hour until we retrain. This way, **no alarms are generated if the model makes erroneous predictions**.

### Alarm Generation Model:

* An alarm is sent approximately **once per hour for each region and transformer if necessary**. When an alarm is sent, it is understood that it should be attended to, and no further alarms are sent until the next hour.
* A **normalized alarm threshold** F(t,tp) has been set. If F > 0.9, we trigger an alarm. This is very conservative, but it can be adjusted to modify the system's sensitivity:

$$F(t,t_p)=max(0,\frac{t^k-t_p^k}{t^k+t_p^k})$$

![F](https://imgur.com/Er5QINL.jpeg)


* If we don’t have training data, predictions, or if an alarm has already been sent previously, and the current temperature recorded by the camera exceeds 100º, we trigger an alarm as a safety measure (possible fire risk).

## Databases and materials:

* Synthetic **Database from 2022 (+41GB)**: For more information on how this database was generated, see reference `[1]` of this document.
Link: https://osf.io/rpt27/


## Simulation Results and Improvements of the New Version:

### CT49014_CATR1:
False positive in the 'in_1' region that is resolved with the new version. As can be seen, the predictions are much more accurate due to frequent retraining and improved preprocessing of the training data.

`V1.0`
![](https://imgur.com/JWg0cx2.jpeg)
`V2.0`
![](https://imgur.com/VHAgZm6.jpeg)

### CT49025_CATR1:
This CT presents numerous gaps and missing images. The acquisition frequency varies: in some cases, it is 5 minutes, in others 10 minutes, or even 15 or 20 minutes, which caused repetitive alarms due to inaccurate predictions resulting from the inconsistency in the training data. We can see how, despite this phenomenon and the inconsistency of the training data, the issue is resolved with the new version.

`V1.0`
![](https://imgur.com/PIBGedO.jpeg)
`V2.0`
![](https://imgur.com/VUF97YK.jpeg)

### CT50877_CATR1:
False positive in the 'region_7' region that is resolved with the new version. As can be seen, the predictions are much more accurate due to frequent retraining and improved preprocessing of the training data.

`V1.0`
![](https://imgur.com/qpkmQg1.jpeg)
`V2.0`
![](https://imgur.com/LkUuVR3.jpeg)

### CT51487_CATR1:
This CT does not exhibit any malfunction in the previous version, but it can be seen that in the new version, the predictions are much more accurate.

`V1.0`
![](https://imgur.com/Y2zfqOL.jpeg)
`V2.0`
![](https://imgur.com/pRmIWH6.jpeg)







## References:

[[1]](https://link.springer.com/chapter/10.1007/978-3-031-61137-7_22) López-García, D., Segovia, F., Rodríguez-Rivero, J., Ramírez, J., Pérez, D., Serrano, R., & Górriz, J. M. (2024, May). RESISTO Project: Automatic Detection of Operation Temperature Anomalies for Power Electric Transformers Using Thermal Imaging. In International Work-Conference on the Interplay Between Natural and Artificial Computation (pp. 225-245). Cham: Springer Nature Switzerland.

[[2]](https://link.springer.com/chapter/10.1007/978-3-031-61137-7_23) Rodríguez-Rivero, J., López-García, D., Segovia, F., Ramírez, J., Górriz, J. M., Serrano, R., ... & Prieto, I. (2024, May). RESISTO Project: Safeguarding the Power Grid from Meteorological Phenomena. In International Work-Conference on the Interplay Between Natural and Artificial Computation (pp. 246-261). Cham: Springer Nature Switzerland.
