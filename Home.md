Welcome to the co-flow-Heat-exchanger wiki!

from scipy.integrate import odeint
import numpy as np
import matplotlib.pyplot as plt
# function that returns dy/dt
def model(y,t):
    dydt = 5*(1.0 - y)
    return dydt

# initial condition
y0 = 0

# time points
t = np.linspace(0,5)

# solve ODE
y = odeint(model,y0,t)

# plot results
plt.plot(t,y)
plt.xlabel('time')
plt.ylabel('y(t)')
plt.show()