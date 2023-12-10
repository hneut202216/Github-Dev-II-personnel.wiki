class Fraction:
    """Class representing a fraction and operations on it

    Author : Hugo Neut
    Date : novembre 2023
    This class allows fraction manipulations through several operations.
    """

    def __init__(self, num : int , den : int):
        """This builds a fraction based on some numerator and denominator.

        PRE :  le dénominateur doit être un chiffre différent de 0.
               le numérateur doit être un chiffre.
        POST : initialisation du numerateur et denominateur ne renvois pas exactement des données.(stock data)
        """
        #assert type(den) == int and type(num) == int, "Le numérateur et/ou le denominateur n'est pas un chiffre"
        self._num = num
        self._den = den
        if den == 0:
            raise ZeroDivisionError("le denominateur ne peut pas être égale a 0.")
        denTemp = den
        pgcd = num
        while denTemp:
            pgcd, denTemp = denTemp, pgcd % denTemp
        if pgcd:
            self._num = self._num//pgcd
            self._den = self._den//pgcd
        if self._den < 0:
            self._den*=-1
            self._num*=-1
    @property
    def numerateur(self):
        return self._num
    @property
    def denominateur(self):
        return self._den

    @property
    def fraction(self):
        return self._num/self._den

    # ------------------ Textual representations ------------------

    def __str__(self):
        """Return a textual representation of the reduced form of the fraction

        PRE :--
        POST : Afficher le resultat de la fraction sous forme de fraction.
        """
        if (self.numerateur % self.denominateur) == 0:
            return f"{self.numerateur}"
        return f"{self.numerateur}/{self.denominateur}"

    def as_mixed_number(self):
        """Return a textual representation of the reduced form of the fraction as a mixed number

        A mixed number is the sum of an integer and a proper fraction

        PRE : --
        POST : retourne un resultat de la fraction avec une unité si numerateur plus grand que dénominateur
        """
        unite = self.numerateur // self.denominateur
        num_fraction = self.numerateur % self.denominateur
        return f"{unite} + {num_fraction}/{self.denominateur}"

    # ------------------ Operators overloading ------------------

    def __add__(self, new_fraction):
        """Overloading of the + operator for fractions

         PRE : new_fraction doit être une instance de fraction
         POST : retourne la fraction de l'adition des deux instance
             raise TypeError : doit faire partie de l'instance Fraction
         """
        if not isinstance(new_fraction, Fraction):
            raise TypeError("new_fraction doit être une instance de Fraction")
        num = self.numerateur*new_fraction.denominateur + new_fraction.numerateur*self.denominateur
        return Fraction(num, self.denominateur*new_fraction.denominateur)
    def __sub__(self, new_fraction):
        """Overloading of the - operator for fractions

        PRE : new_fraction doit être une instance de fraction
        POST : retourne la fraction de la soustraction des deux instances
                 raise TypeError : doit faire partie de l'instance Fraction
        """

        if not isinstance(new_fraction, Fraction):
            raise TypeError("new_fraction doit être une instance de Fraction")
        num = self.numerateur*new_fraction.denominateur - new_fraction.numerateur*self.denominateur
        return Fraction(num, self.denominateur*new_fraction.denominateur)
    def __mul__(self, new_fraction):
        """Overloading of the * operator for fractions

        PRE : new_fraction doit être une instance de fraction
        POST : retourne une fraction de la multiplication des deux instances
             raise TypeError : doit faire partie de l'instance Fraction
        """
        if not isinstance(new_fraction, Fraction):
            raise TypeError("new_fraction doit être une instance de Fraction")
        return Fraction(self.numerateur*new_fraction.numerateur, self.denominateur*new_fraction.denominateur)
    def __truediv__(self, new_fraction):
        """Overloading of the / operator for fractions

        PRE : new_fraction doit être une instance de fraction
        POST : retourne une nouvelle fraction de la division des deux instance
            raise TypeError : doit faire partie de l'instance Fraction
        """
        if not isinstance(new_fraction, Fraction):
            raise TypeError("new_fraction doit être une instance de Fraction")
        if new_fraction.numerateur == 0:
            raise ZeroDivisionError("le numerateur de la nouvelle fraction doit être plus grand que 0.")
        return Fraction(self.numerateur*new_fraction.denominateur, self.denominateur*new_fraction.numerateur)
    def __pow__(self, new_fraction):
        """Overloading of the ** operator for fractions

        PRE : new_fraction le données entré doit être un chiffre
        POST :retourne une fraction de l'instance exposant un chiffre.
                raise ZeroDivisionError : new_fraction doit etre un chiffre
        """
        if not isinstance(new_fraction, int):
            raise TypeError("new_fraction doit être un un chiffre")
        return Fraction(self.numerateur ** new_fraction, self.denominateur ** new_fraction)
    def __eq__(self, new_fraction):
        """Overloading of the == operator for fractions

        PRE : new_fraction doit être une instance de fraction
        POST : retourne vrai ou faux si les fraction sont identique
                 raise TypeError : doit faire partie de l'instance Fraction

        """
        if not isinstance(new_fraction,Fraction):
            raise TypeError("new_fraction doit être une instance de Fraction")
        return self.fraction == new_fraction.fraction
    def __float__(self):
        """Returns the decimal value of the fraction

        PRE : ?
        POST : retourne le resultat sous format decimal
        """
        return self.numerateur / self.denominateur


    # TODO : [BONUS] You can overload other operators if you wish (ex : <, >, ...)

    def __lt__(self, new_fraction):
        """
                <
        PRE : new_fraction doit être une instance de fraction
        POST :  retourne true si Fraction est stricteement plus grand que other
                 raise TypeError : doit faire partie de l'instance Fraction
        """
        if not isinstance(new_fraction,Fraction):
            raise TypeError("new_fraction doit être une instance de Fraction")
        return self.fraction < new_fraction.fraction
    def __gt__(self, new_fraction):
        """
                >
        PRE : new_fraction doit être une instance de fraction
        POST : retourne true si Fraction est stricteement plus grand que other
             raise TypeError : doit faire partie de l'instance Fraction
        """
        if not isinstance(new_fraction,Fraction):
            raise TypeError("new_fraction doit être une instance de Fraction")
        return self.fraction > new_fraction.fraction
    def __ne__(self, new_fraction):
        """
                    !=
        PRE : new_fraction doit être une instance de fraction
        POST : retoune true si les deux fraction sont differents , false si se sont les même
             raise TypeError : doit faire partie de l'instance Fraction
        """
        if not isinstance(new_fraction,Fraction):
            raise TypeError("new_fraction doit être une instance de Fraction")
        return self.fraction != new_fraction.fraction
    def __le__(self, new_fraction):
        """
                    <=
        PRE : new_fraction doit être une instance de fraction
        POST : retourne true si Fraction est plus petit ou egale a other, False si il est strictement plus grand
                 raise TypeError : doit faire partie de l'instance Fraction
        """
        if not isinstance(new_fraction,Fraction):
            raise TypeError("new_fraction doit être une instance de Fraction")
        return self.fraction <= new_fraction.fraction
    def __ge__(self, new_fraction):
        """
                    >=
        PRE : new_fraction doit être une instance de fraction
        POST : retourne true si Fraction est plus grand ou egale a other, False si il est strictement plus petit
                 raise TypeError : doit faire partie de l'instance Fraction
        """
        if not isinstance(new_fraction,Fraction):
            raise TypeError("new_fraction doit être une instance de Fraction")
        return self.fraction >= new_fraction.fraction

    # ------------------ Properties checking  ------------------
    def is_zero(self):
        """Check if a fraction's value is 0

        PRE : prend le numerateur et denominateur de la fraction
        POST : renvois vrai ou faux si le resultat est égal a 0
        """

        return self.numerateur == 0

    def is_integer(self):
        """Check if a fraction is integer (ex : 8/4, 3, 2/2, ...)

        PRE : prend le numerateur et le denominateur de la fraction
        POST : retoune vrai ou faaux si la fraction est un chiffre entier
        """

        return (self.numerateur % self.denominateur) == 0

    def is_proper(self):
        """Check if the absolute value of the fraction is < 1

        PRE : prendre le numérateur et le denominateur de la fraction
        POST : retourne vrai ou faux si la fractionext un chiffre plus grand que 1 ou plus petite que -1
        """


        return abs(self.numerateur / self.denominateur) < 1


    def is_unit(self):
        """Check if a fraction's numerator is 1 in its reduced form

        PRE : prendre le numérateur et le denominateur de la fonction (num != 0)
        POST : retourne vrai ou faux si la fraction est égale a 1 au finale
                raise ZeroDivisionError : le numérateur doit être différents de 0
        """
        if self.numerateur == 0:
            raise ZeroDivisionError("le denominateur ne peut pas être égale a 0.")
        return (self.numerateur % self.denominateur) == 0

    def is_adjacent_to(self, new_fraction):
        """Check if two fractions differ by a unit fraction
        Two fractions are adjacents if the absolute value of the difference them is a unit fraction

        PRE : prendre le numérateur et le denominateur de la fonction , new_fraction doir être une instance de Fraction
        POST : retourne vrai ou faux si la fraction est 1 de plus que l'autre ( suite de 1)
                raise TypeError : doit faire partie de l'instance Fraction
        """
        if not isinstance(new_fraction, Fraction):
            raise TypeError("new_fraction ne fait pas partie de Fraction")
        return (self.fraction + 1 == new_fraction.fraction) or (new_fraction.fraction + 1 == self.fraction)

if __name__ == '__main__':
    try:
        result1 = Fraction(1, 2)
        print(result1)
    except ZeroDivisionError as e:
        print(e)
    try:
        result2 = Fraction(1, 0)
        print(result2)
    except ZeroDivisionError as e:
        print(e)

    print(result1.denominateur)
    print(result1.is_integer())
    print(result1.is_proper())
    print(result1.is_integer())
    print(result1.is_unit())

