# Electromyograph Wiki:## 

## The sensor:
![myoware muscle sensor](https://lh6.googleusercontent.com/qm8aRWwm2_CAsllhTdOGbWp3ufTDLnjoa9RAYxMawzwmsdCjEAV_UKFe35vOF2dIVq__jietn3jij78=w1920-h925-rw)

## Set up your Photon:
The code for the Photon is simply reading from whatever input pin you connect either the raw analog or processed signal to. I used Analogue 0 for mine. 

`

    void setup()

    {
    }
    void loop()
    {
    // sample once per second
    delay(1000);
    fsrReading = analogRead(fsrAnalogPin);
    char s[100];
    sprintf(s, "%d", fsrReading);
    Particle.publish("Muscle Level", s);
    }
`
![](https://lh6.googleusercontent.com/fzJZCnQxkgUHyedBpT-7DjgFclAKWJW6VUKfCUSzze4zzrKC-3AUrNOZc0NLBoOaLp-3wf1bdTMXx9c=w1920-h925-rw)

