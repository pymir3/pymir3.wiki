This page shows the result of executing some scripts in particular datasets. You may use them to check if your installation works fine.

# ICASSP2013 Scripts
These are the implementations whose results were published in my ICASSP-2013 paper: T. F. Tavares, J. G. A. Barbedo, R. Attux, and A. Lopes. Unsupervised training of detection threshold for polyphonic musical note tracking based on event periodicity. In 38th International Conference on Acoustics, Speech, and Signal Processing (ICASSP), pages 21–25, 2013.

    sh scripts/icassp2013_baseline.sh datasets/Piano
    Recall:    mean=0.880356, std_dev=0.085181
    Precision: mean=0.875087, std_dev=0.050964
    F-Measure: mean=0.876434, std_dev=0.062336

    sh scripts/icassp2013_tavares.sh datasets/Piano    
    Recall:    mean=0.718152, std_dev=0.196977
    Precision: mean=0.870357, std_dev=0.131552
    F-Measure: mean=0.762015, std_dev=0.148388

    sh scripts/icassp2013_baseline_betabase.sh datasets/Piano
    Recall:    mean=0.898522, std_dev=0.057683
    Precision: mean=0.875265, std_dev=0.073308
    F-Measure: mean=0.884614, std_dev=0.054475
