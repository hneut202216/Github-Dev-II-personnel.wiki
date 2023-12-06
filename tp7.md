class Fraction:
    """Class representing a fraction and operations on it

    Author : Hugo Neut
    Date : novembre 2023
    This class allows fraction manipulations through several operations.
    """

    def __init__(self, num=0, den=1):
        """This builds a fraction based on some numerator and denominator.

        PRE : den == 0  and den == int, le dénominateur doit être un chiffre différent de 0.
              num == int, le numérateur doit être un chiffre.
        POST : initialisation du numerateur et denominateur ne renvois pas exactement des données.(stock data)
        """
        assert type(den) == int and type(num) == int, "Le numérateur et/ou le denominateur n'est pas un chiffre"
        self._num = num
        self._den = den
        try:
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
        except ZeroDivisionError as e:
            print(f"erreur : {e}")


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

         PRE : new_fraction == instance-> Fraction , doit être une instance de fraction
         POST : retourne la fraction de l'adition des deux instance
         """
        try:
            if isinstance(new_fraction, Fraction):
                num = self.numerateur*new_fraction.denominateur + new_fraction.numerateur*self.denominateur
                return Fraction(num, self.denominateur*new_fraction.denominateur)
            else:
                raise TypeError("La donnée ajouté n'est pas un fraction de la classe Fraction")
        except TypeError as e:
            print(f"Une erreur s'est produite : {e}.")
        except Exception as e:
            print(f"Une erreur s'est produite : {e}. ils ne peuvent pas être additionnés.")

    def __sub__(self, new_fraction):
        """Overloading of the - operator for fractions

        PRE : new_fraction == instance-> Fraction, doit être une instance de fraction
        POST : retourne la fraction de la soustraction des deux instances
        """
        try:
            if isinstance(new_fraction, Fraction):
                num = self.numerateur*new_fraction.denominateur - new_fraction.numerateur*self.denominateur
                return Fraction(num, self.denominateur*new_fraction.denominateur)
            else:
                raise TypeError("La donnée ajouté n'est pas un fraction de la classe Fraction")
        except TypeError as e:
            print(f"Une erreur s'est produite : {e}.")
        except Exception as e:
            print(f"Une erreur s'est produite : {e}. ils ne peuvent pas être soustrait.")

    def __mul__(self, new_fraction):
        """Overloading of the * operator for fractions

        PRE : new_fraction == instance-> Fraction, doit être une instance de fraction
        POST : retourne une fraction de la multiplication des deux instances
        """
        try:
            if isinstance(new_fraction, Fraction):
                return Fraction(self.numerateur*new_fraction.numerateur, self.denominateur*new_fraction.denominateur)
            else:
                raise TypeError("La donnée ajouté n'est pas un fraction de la classe Fraction")
        except TypeError as e:
            print(f"Une erreur s'est produite : {e}.")
        except Exception as e:
            print(f"Une erreur s'est produite : {e}. ils ne peuvent pas être multiplié.")


    def __truediv__(self, new_fraction):
        """Overloading of the / operator for fractions

        PRE : new_fraction == instance-> Fraction, doit être une instance de fraction
        POST : retourne une nouvelle fraction de la division des deux instance
        """
        try:
            if isinstance(new_fraction, Fraction):
                if new_fraction.numerateur != 0:
                    return Fraction(self.numerateur*new_fraction.denominateur, self.denominateur*new_fraction.numerateur)
                else:
                    raise ZeroDivisionError("le numerateur de la nouvelle fraction doit être plus grand que 0.")
            else:
                raise TypeError("La donnée ajouté n'est pas un fraction de la classe Fraction")
        except (ZeroDivisionError, TypeError) as e:
            print(f"Une erreur s'est produite : {e}.")

        except Exception as e:
            print(f"Une erreur s'est produite : {e}. ils ne peuvent pas être divisées.")


    def __pow__(self, new_fraction):
        """Overloading of the ** operator for fractions

        PRE : new_fraction == int, le données entré doit être un chiffre
        POST :retourne une fraction de l'instance exposant un chiffre.
        """
        try:
            if new_fraction != int:
                return Fraction(self.numerateur ** new_fraction, self.denominateur ** new_fraction)
            else:
                raise TypeError("la donnéee entrée n'est pas un chiffre.")

        except TypeError as e:
            print(f"Une erreur s'est produite : {e}")
        except Exception as e:
            print(f"Une erreur s'est produite : {e}.  ne peut pas être l'exopsant de l'autre")


    def __eq__(self, new_fraction):
        """Overloading of the == operator for fractions

        PRE : new_fraction == instance->Fraction, doit être une instance de fraction
        POST : retourne vrai ou faux si les fraction sont identique

        """
        try:
            if isinstance(new_fraction, Fraction):
                return self.fraction == new_fraction.fraction
            else:
                raise TypeError("La donnée ajouté n'est pas un fraction de la classe Fraction")
        except TypeError as e:
            print(f"Une erreur s'est produite : {e}.")
        except Exception as e:
            print(f"Une erreur s'est produite : {e}. ils ne sont pas égaux.")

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
        PRE : new_fraction == instance->Fraction, doit être une instance de fraction
        POST :  retourne true si Fraction est stricteement plus grand que other
        """
        try:
            if isinstance(new_fraction, Fraction):
                return self.fraction < new_fraction.fraction
            else:
                raise TypeError("new_fraction doit être une instance de Fraction")
        except TypeError as e:
            print(f"erreur : {e}")
        except Exception as e:
            print(f"erreur : {e}")


    def __gt__(self, new_fraction):
        """
                >
        PRE : new_fraction == instance->Fraction, doit être une instance de fraction
        POST : retourne true si Fraction est stricteement plus grand que other
        """
        try:
            if isinstance(new_fraction, Fraction):
                return self.fraction > new_fraction.fraction
            else:
                raise TypeError("new_fraction doit être une instance de Fraction")
        except TypeError as e:
            print(f"erreur : {e}")
        except Exception as e:
            print(f"erreur : {e}")

    def __ne__(self, new_fraction):
        """
                    !=
        PRE : new_fraction == instance->Fraction, doit être une instance de fraction
        POST : retoune true si les deux fraction sont differents , false si se sont les même
        """
        try:
            if isinstance(new_fraction, Fraction):
                return self.fraction != new_fraction.fraction
            else:
                raise TypeError("new_fraction doit être une instance de Fraction")
        except TypeError as e:
            print(f"erreur : {e}")
        except Exception as e:
            print(f"erreur : {e}")

    def __le__(self, new_fraction):
        """
                    <=
        PRE : new_fraction == instance->Fraction, doit être une instance de fraction
        POST : retourne true si Fraction est plus petit ou egale a other, False si il est strictement plus grand
        """
        try:
            if isinstance(new_fraction, Fraction):
                return self.fraction <= new_fraction.fraction
            else:
                raise TypeError("new_fraction doit être une instance de Fraction")
        except TypeError as e:
            print(f"erreur : {e}")
        except Exception as e:
            print(f"erreur : {e}")

    def __ge__(self, new_fraction):
        """
                    >=
        PRE : new_fraction == instance->Fraction, doit être une instance de fraction
        POST : retourne true si Fraction est plus grand ou egale a other, False si il est strictement plus petit
        """
        try:
            if isinstance(new_fraction, Fraction):
                return self.fraction >= new_fraction.fraction
            else:
                raise TypeError("new_fraction doit être une instance de Fraction")
        except TypeError as e:
            print(f"erreur : {e}")
        except Exception as e:
            print(f"erreur: {e}")


    # ------------------ Properties checking  ------------------

    def is_zero(self):
        """Check if a fraction's value is 0

        PRE : prend le numerateur et denominateur de la fraction
        POST : renvois vrai ou faux si le resultat est égal a 0
        """
        try:
            return self.numerateur == 0
        except Exception as e:
            print(f"erreur: {e}")
    def is_integer(self):
        """Check if a fraction is integer (ex : 8/4, 3, 2/2, ...)

        PRE : prend le numerateur et le denominateur de la fraction
        POST : retoune vrai ou faaux si la fraction est un chiffre entier
        """

        try:
            return (self.numerateur % self.denominateur) == 0
        except Exception as e:
            print(f"erreur: {e}")
    def is_proper(self):
        """Check if the absolute value of the fraction is < 1

        PRE : prendre le numérateur et le denominateur de la fraction
        POST : retourne vrai ou faux si la fractionext un chiffre plus grand que 1 ou plus petite que -1
        """

        try:
            return abs(self.numerateur / self.denominateur) < 1
        except Exception as e:
            print(f"erreur: {e}")

    def is_unit(self):
        """Check if a fraction's numerator is 1 in its reduced form

        PRE : prendre le numérateur et le denominateur de la fonction (num != 0)
        POST : retourne vrai ou faux si la fraction est égale a 1 au finale
        """
        try:

            if self.numerateur != 0:
                return (self.numerateur % self.denominateur) == 0
            else:
                raise ZeroDivisionError("le numérateur ne peut pas être égale a 0.")
        except ZeroDivisionError as e:
            print(f"erreur: {e}")
        except Exception as e:
            print(f"erreur: {e}")

    def is_adjacent_to(self, new_fraction):
        """Check if two fractions differ by a unit fraction
        Two fractions are adjacents if the absolute value of the difference them is a unit fraction

        PRE : prendre le numérateur et le denominateur de la fonction
        POST : retourne vrai ou faux si la fraction est 1 de plus que l'autre ( suite de 1)
        """
        try:
            if isinstance(new_fraction, Fraction):
                return (self.fraction + 1 == new_fraction.fraction) or (new_fraction.fraction + 1 == self.fraction)
            else:
                raise TypeError("new_fraction ne fait pas partie de Fraction")
        except TypeError as e:
            print(f"erreur: {e}")
        except Exception as e:
            print(f"erreur: {e}")
