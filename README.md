# Pricing-Different-Options
This is a python notebook for Pricing of European, American and Asian calls and puts using a binomial tree and trinomial tree

## Step 1: Pricing of European and American calls and puts using a binomial tree

For the following values and parameters: 
𝑆0=100; 𝑟=5%; σ=20%; 𝑇=3 𝑚𝑜𝑛𝑡ℎ𝑠

I work with European calls and puts using a binomial tree then repeat the work with American calls and puts using a binomial tree

    • Price an ATM European call and put using a binomial tree
    
    • Compute the Greek Delta for the European call and European put at time 0
    
    • Compute the sensitivity of previous put and call option prices to a 5% increase in volatility (from 20% to 25%). 

## Step 2: Pricing European and American options using a trinomial tree: 

    • By selecting 5 strike prices so that Call options are: Deep OTM, OTM, ATM, ITM, and Deep ITM. (E.g., by selecting moneyness of 90%, 95%, ATM, 105%, 110%; where moneyness is measured as K/S0)
    
    • Using the trinomial tree, I price the Call option corresponding to the 5 different strikes selected. Then I do the same process for Put option.
    
    • The same process is repeated for Pricing American call and Put options using trinomial tree. 

### provided graphs and confirmations: 

    • Graph #1. Graph European call prices and put prices versus stock prices.
      
    • Graph #2. Graph American call prices and put prices versus stock prices.
      
    • Graph #3. Graph European and American call prices versus strike.
      
    • Graph #4. Graph European and American put prices versus strike.
      
    • Put-Call Parity Check (European vs American)

## Step 3: Pricing American and Asian Put option, Compute dynamic Delta Hedging for a real-world scenario

    • I am Using the following data: S0=180, r =2%, sigma=25%, T=6 months, K = 182,  to price an American Put option. Still, I am the seller of this put. using a 25-step binomial tree.
      
    • I compute the delta hedging needed at each node in each step. And showing the evolution of the cash-account throughout the different steps for one path of your choice. 
      
    • The same process is repeated for Asian ATM Put option.
