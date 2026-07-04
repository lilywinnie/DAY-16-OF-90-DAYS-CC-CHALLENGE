# DAY-16-OF-90-DAYS-CC-CHALLENGE

# 1. The Gift


Om has X rupees. He wants to gift a laptop worth N rupees to his girlfriend.

We know that Om is the technical secretary of IIIT-A and has access to the Gymkhana funds of IIIT-A. Currently there are M rupees in the fund and Om can use the fund as much as he wants.

Find whether Om can gift his girlfriend a new laptop.

Input Format

The first and only line of input contains three space-separated integers X, N, and M — the amount Om has, the price of the laptop, and the amount present in the Gymkhana fund respectively.


Output Format

For each input, output YES if Om can buy the laptop and NO otherwise.

You may print each character in uppercase or lowercase. For example YES, Yes, yes, and yES are all considered the same.

Constraints

1≤X,N,M≤10^3
 
Sample 1:

Input

5 10 15

Output

YES

Explanation:
Om uses 5 rupees from Gymkhana fund. So, the amount he has is 5+5=10 rupees. He can buy the laptop with cost 10 rupees.

Sample 2:

Input

4 50 7

Output

NO

Explanation:
Even if Om uses the whole Gymkhana fund, he won't be able to buy the laptop.

    
    #include <bits/stdc++.h>
    using namespace std;
    
    int main() {
    
        int X, N, M;
        cin >> X >> N >> M;
        
        if (X + M >= N) {
            cout << "YES\n";
        } else {
            cout << "NO\n";
        }
        
        return 0;}


# 2. Clearance Sale


Chef's favorite clothing store is holding a clearance sale: for every 2 t-shirts bought, you receive a third one for free!

Chef bought and paid for X t-shirts from the shop. It is guaranteed that X is even.
How many t-shirts did Chef get from the shop in total?

Input Format

The first and only line of input contains a single even integer X, the number of t-shirts Chef paid for.

Output Format

For each test case, output on a new line one integer: the total number of t-shirts Chef will get from the store.

Constraints

2≤X≤100 

X is even.

Sample 1:

Input

30

Output

45

Explanation:

Chef paid for 30 t-shirts. Every two t-shirts will give Chef one extra free t-shirt, so Chef will get 30/2 =15 free t-shirts.
The total number of t-shirts is hence 30+15=45.

Sample 2:

Input

88

Output

132

Explanation:

Chef paid for 88 t-shirts. Every two t-shirts will give Chef one extra free t-shirt, so Chef will get 88/2 =44 free t-shirts.
The total number of t-shirts is hence 88+44=132.

Sample 3:

Input

4

Output

6

Explanation:

Chef paid for 4 t-shirts. Every two t-shirts will give Chef one extra free t-shirt, so Chef will get 4/2 =2 free t-shirts.
The total number of t-shirts is hence 4+2=6.


    #include <bits/stdc++.h>
    using namespace std;
    
    int main() {

        int X;
        cin >> X;
        
        // Total t-shirts = paid shirts + free shirts
        cout << X + (X / 2) << "\n";
        
        return 0;}


# 3. True and False Paper


Alice wrote an exam containing N true or false questions (i.e. questions whose answer is either true or false). Each question is worth 1 mark and there is no negative marking in the examination. Alice scored K marks out of N.

Bob wrote the same exam but he marked each and every question as the opposite of what Alice did, i.e, for whichever questions Alice marked true, Bob marked false and for whichever questions Alice marked false, Bob marked true.

Determine the score of Bob.

Input Format

The first line contains a single integer T — the number of test cases. Then the test cases follow.
The first and only line of each test case contains two space-separated integers N and K — the total number of questions in the exam and the score of Alice.

Output Format

For each test case, output on a new line the score of Bob.

Constraints

1≤T≤2000

1≤N≤100

0≤K≤N

Sample 1:

Input

3

1 1

50 0

100 76


Output

0

50

24

Explanation:

Test case 1:
There was one question in the exam and Alice answered it correctly. This means that Bob will surely answer it incorrectly. Therefore Bob's score is zero.

Test case 2: 
Alice answered all the questions incorrectly, and so Bob will surely answer all the questions correctly. Therefore Bob's score is 50.


        #include <bits/stdc++.h>
        using namespace std;
        
        int main() {
            
            int t;
            cin >> t;
            
            while (t--) {
                
                int N,K;
                cin >> N>>K;
                
                cout << N-K << endl;
                
            }
        }


# 4. Rating Improvement


Chef's current rating is X, and he wants to improve it. It is generally recommended that a person with rating X should solve problems whose difficulty lies in the range [X,X+200], i.e, problems whose difficulty is at least X and at most X+200.

You find out that Chef is currently solving problems with a difficulty of Y.

Is Chef following the recommended practice or not?


Input Format

The first line of input will contain a single integer T, denoting the number of test cases. The description of the test cases follows.
Each test case consists of a single line of input, containing two space-separated integers X,Y.

Output Format

For each test case, output on a new line YES if Chef is following the recommended practice style, and NO otherwise.

Each letter of the output may be printed in either lowercase or uppercase. For example, the strings YES, yEs, and Yes will be considered identical.

Constraints

1≤T≤100

1≤X,Y≤4000

Sample 1:

Input

5

1300 1500

1201 1402

300 4000

723 805

1330 512


Output

YES

NO

NO

YES

NO

Explanation:

Test case 1: Chef's current rating is 1300, so he should solve problems with difficulty lying in [1300,1500]. Since 1500 lies in [1300,1500], Chef is doing his practice in a recommended way :)

Test case 2: Chef's current rating is 1201, so he should solve problems with difficulty lying in [1201,1401]. Since 1402 does not lie in [1201,1401], Chef is not doing his practice in a recommended way :(

Test case 3: Chef's current rating is 300, so he should solve problems with difficulty lying in [300,500]. Since 4000 does not lie in [300,500], Chef is not doing his practice in a recommended way :(

Test case 4: Chef's current rating is 723, so he should solve problems with difficulty lying in [723,923]. Since 805 lies in [723,923], Chef is doing his practice in a recommended way :)

Test case 5: Chef's current rating is 1330, so he should solve problems with difficulty lying in [1330,1530]. Since 512 does not lie in [1330,1530], Chef is not doing his practice in a recommended way :(


    #include <bits/stdc++.h>
    using namespace std;
    
    int main() {
    
        int t;
        cin >> t;
        
        while (t--) {
            int X, Y;
            cin >> X >> Y;
            
            if (Y >= X && Y <= (X + 200)) {
                cout << "YES\n";
            } else {
                cout << "NO\n";
            }
        }
        
        return 0;
    }



# 5. Height of Rationals


In a recent breakthrough in mathematics, the proof utilized a concept called Height.

Consider a fraction a/b . Its Height is defined as the maximum of its numerator and denominator. So, for example, the Height of 3/19  would be 19, and the Height of 27/4  would be 27.

Given a and b, find the Height of a/b .

Input Format

The only line of input contains two integers, a and b.

Output Format

Output a single integer, which is the Height of a/b .

Constraints

1≤a,b≤100

a and b do not have any common factors.

Sample 1:

Input

3 19

Output

19

Explanation:

The maximum of {3,19} is 19. Hence the Height of 3/19  is 19.

Sample 2:

Input

27 4

Output

27

Explanation:

The maximum of {27,4} is 27. Hence the Height of 27/4  is 27.


        #include <bits/stdc++.h>
        using namespace std;
        
        int main() {
            
            int a, b;
            cin >> a >> b;
            
            cout << max(a, b) << "\n";
            
            return 0;}
