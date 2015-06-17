The basic functionalities of the functions, their input-output relationships and use cases are explained here.

## Basic Usage of the Package

## Functions and Variables by Files
#### PitchDistribution
This is the data structure that wraps the related data to a pitch distribution. It is used for passing distributions between functions, as well as saving and retrieving them.

###### Attributes:
* _pd_bins:_ This variable holds the bins of a pitch distribution (or histogram). This is a monotonically increasing, equally spaced sequence.
* _pd_vals:_ This is the values of the pitch distribution (or histogram). For the sake of comparability and consistency, these values are scaled, i.e. the area under this curve is one.  
* _ref_freq:_ This frequency stores the reference frequency used while the distribution's values are calculated. It is used when a value is required to be converted back to Hz. 