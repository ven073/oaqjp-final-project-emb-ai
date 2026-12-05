"""Validate the five emotions required by the final project."""

import unittest
from EmotionDetection.emotion_detection import emotion_detector


class TestEmotionDetector(unittest.TestCase):
    """Test every required statement against the real Watson service."""

    def check_emotion(self, text, expected):
        """Compare a statement's dominant emotion with its expected label."""
        self.assertEqual(emotion_detector(text)["dominant_emotion"], expected)

    def test_joy(self):
        """Detect joy."""
        self.check_emotion("I am glad this happened", "joy")

    def test_anger(self):
        """Detect anger."""
        self.check_emotion("I am really mad about this", "anger")

    def test_disgust(self):
        """Detect disgust."""
        self.check_emotion("I feel disgusted just hearing about this", "disgust")

    def test_sadness(self):
        """Detect sadness."""
        self.check_emotion("I am so sad about this", "sadness")

    def test_fear(self):
        """Detect fear."""
        self.check_emotion("I am really afraid that this will happen", "fear")


if __name__ == "__main__":
    unittest.main(verbosity=2)
