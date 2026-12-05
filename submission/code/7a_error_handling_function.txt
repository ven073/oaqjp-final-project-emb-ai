"""Detect emotions with Watson NLP and handle invalid input."""

import json
import requests


def emotion_detector(text_to_analyze):
    """Return five scores and their dominant emotion, or None on error."""
    url = ("https://sn-watson-emotion.labs.skills.network/v1/"
           "watson.runtime.nlp.v1/NlpService/EmotionPredict")
    headers = {"grpc-metadata-mm-model-id":
               "emotion_aggregated-workflow_lang_en_stock"}
    names = ("anger", "disgust", "fear", "joy", "sadness")
    invalid_result = dict.fromkeys(names + ("dominant_emotion",))
    text = text_to_analyze.strip() if isinstance(text_to_analyze, str) else ""
    payload = {"raw_document": {"text": text}}
    try:
        response = requests.post(url, json=payload, headers=headers, timeout=30)
        if response.status_code == 400:
            return invalid_result
        response.raise_for_status()
        prediction = json.loads(response.text)["emotionPredictions"][0]
        scores = prediction["emotion"]
        result = {name: scores[name] for name in names}
        result["dominant_emotion"] = max(result, key=result.get)
        return result
    except (requests.RequestException, ValueError, KeyError, IndexError, TypeError):
        return invalid_result
