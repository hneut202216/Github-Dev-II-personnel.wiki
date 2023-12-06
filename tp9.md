from tp7 import Fraction
import unittest

class NegativeParamException(Exception) :
    pass

class FactTestCase(unittest.TestCase):
    def test_fraction_deno_diff_zero(self):
        self.assertEqual(str(Fraction(1, 2)), "1/2","Fraction(1,2) == 1/2")
        self.assertEqual(str(Fraction(1, 1)), "1","Fraction(1,1) == 1")
        self.assertEqual(str(Fraction(2, 6)), "1/3", "Fraction(1,3) == 1/3")
        self.assertEqual(str(Fraction(4, 2)), "2", "Fraction(4,2) == 2")
        self.assertEqual(str(Fraction(-2, 6)), "-1/3", "Fraction(-1,3) = -1/3")
        self.assertEqual(str(Fraction(-2, -6)), "1/3", "Fraction(-2,-6) == 1/3")

    #def test_fraction_deno_egal_zero(self):
     #   self.assertRaises(ZeroDivisionError, Fraction, 1, 0)
    def test_fraction_as_mixed(self):
        self.assertEqual(str(Fraction(3,2).as_mixed_number()) , "1 + 1/2", "Fraction(3,2).as_mixed_number() == (1 + 1/2)")
    def test_fraction__add__(self):
        self.assertEqual(str(Fraction(1,2)+Fraction(1,2)), "1", "Fraction(1,2)+Fraction(1,2) == 1")
    def test_fraction__sub__(self):
        self.assertEqual(str(Fraction(1,2)-Fraction(1,2)), "0", "Fraction(1,2)-Fraction(1,2) == 0")
    def test_fraction__mul__(self):
        self.assertEqual(str(Fraction(1,2)*Fraction(1,2)), "1/4", "Fraction(1,2)*Fraction(1,2) == 1/4")
    def test_fraction__truediv__(self):
        self.assertEqual(str(Fraction(1, 2) / Fraction(1, 2)), "1", "Fraction(1,2)/Fraction(1,2) == 1")
    def test_fraction__pow__(self):
        self.assertEqual(str(Fraction(4, 2) ** 2), "4", "Fraction(4, 2) ** 2   == 4")
    def test_fraction__eq__(self):
        self.assertEqual(str(Fraction(1,2) == Fraction(1, 2)), "True", "(Fraction(1,2) == Fraction(1,2)) == True")
        self.assertEqual(str(Fraction(1, 2) == Fraction(4, 2)), "False", "(Fraction(1,2) == Fraction(2,2)) == False")
    def test_fraction__float__(self):
        self.assertEqual(str(float(Fraction(1, 2))), "0.5", "float(Fraction(1,2)) == 0.5")


    #BONUS
    def test_fraction__lt__(self):
        self.assertEqual(str(Fraction(1,2) < Fraction(1, 2)), "False", "(Fraction(1,2) < Fraction(1,2)) == False")
        self.assertEqual(str(Fraction(1, 2) < Fraction(2, 2)), "True", "(Fraction(1,2) < Fraction(2,2)) == True")
    def test_fraction__gt__(self):
        self.assertEqual(str(Fraction(1,2) > Fraction(1, 2)), "False", "(Fraction(1,2) > Fraction(1,2)) == False")
        self.assertEqual(str(Fraction(4, 2) > Fraction(1, 2)), "True", "(Fraction(4,2) > Fraction(2,2)) == True")
    def test_fraction__ne__(self):
        self.assertEqual(str(Fraction(1,2) != Fraction(4, 2)), "True", "(Fraction(1,2) != Fraction(2,2)) == True")
        self.assertEqual(str(Fraction(1, 2) != Fraction(1, 2)), "False", "(Fraction(1,2) != Fraction(1,2)) == False")
    def test_fraction__le__(self):
        self.assertEqual(str(Fraction(1, 2) <= Fraction(1, 2)), "True", "(Fraction(1,2) <= Fraction(1,2)) == True")
        self.assertEqual(str(Fraction(2, 2) <= Fraction(1, 2)), "False", "(Fraction(2,2) <= Fraction(1,2)) == False")
    def test_fraction__ge__(self):
        self.assertEqual(str(Fraction(1, 2) >= Fraction(1, 2)), "True", "(Fraction(1,2) >= Fraction(1,2)) == True")
        self.assertEqual(str(Fraction(1, 2) >= Fraction(2, 2)), "False", "(Fraction(1,2) >= Fraction(2,2)) == False")

    #fin BONUS

    def test_fraction_isZero(self):
        self.assertEqual(str(Fraction(0, 2).is_zero()), "True", "Fraction(0,2)is_zero == True")
        self.assertEqual(str(Fraction(1, 2).is_zero()), "False", "Fraction(1,2)is_zero == False")
    def test_fraction_isInteger(self):
        self.assertEqual(str(Fraction(0, 2).is_integer()), "True", "Fraction(0, 2).is_integer() == True")
        self.assertEqual(str(Fraction(1, 2).is_integer()), "False", "Fraction(1, 2).is_integer() == False")
    def test_fraction_isProper(self):
        self.assertEqual(str(Fraction(0, 2).is_proper()), "True", "Fraction(0, 2).is_proper() == True")
        self.assertEqual(str(Fraction(3, 2).is_proper()), "False", "Fraction(3, 2).is_proper() == False")
    def test_fraction_isUnit(self):
        self.assertEqual(str(Fraction(1, 1).is_unit()), "True", "Fraction(2, 2).is_unit()== Truejebej")
        self.assertEqual(str(Fraction(1, 2).is_unit()), "False", "Fraction(1, 2).is_unit() == Falsderfcre")
    def test_fraction_is_adjascent_to(self):
        self.assertEqual(str(Fraction(0, 2).is_adjacent_to(Fraction(2,2))), "True", "Fraction(0, 2).is_adjacent_to(Fraction(2,2)) == Trueebhbe")
        self.assertEqual(str(Fraction(1, 2).is_adjacent_to(Fraction(1,2))), "False", "Fraction(1, 2).is_adjacent_to(Fraction(1,2)) == False")


if __name__ == '__main__':
    unittest.main(argv=['first-arg-is-ignored'], exit=False)
