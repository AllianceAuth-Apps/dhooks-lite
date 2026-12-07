========
Examples
========

The source code of these examples is in the
`examples <https://github.com/AllianceAuth-Apps/dhooks-lite/tree/master/examples>`_
folder.

Hello World
===========

Minimal example for posting a message.

.. code-block:: python

    from dhooks_lite import Webhook

    hook = Webhook(DISCORD_WEBHOOK_URL)
    hook.execute("Hello, World!")

.. image:: https://i.imgur.com/t3mxMAJ.png
   :alt: Hello World

Custom username and avatar
==========================

Posting a message with a custom username and avatar.

.. code-block:: python

    from dhooks_lite import Webhook

    hook = Webhook(
        DISCORD_WEBHOOK_URL,
        username="Bruce Wayne",
        avatar_url="https://i.imgur.com/thK8erv.png",
    )
    hook.execute("I am Batman!")

.. image:: https://i.imgur.com/mseg2Yx.png
   :alt: Custom username and avatar

Embeds
======

A message with two embeds, using all available features (shortened):

.. code-block:: python

    import datetime

    from dhooks_lite import Author, Embed, Field, Footer, Image, Thumbnail, Webhook

    hook = Webhook(DISCORD_WEBHOOK_URL)
    e1 = Embed(
        description="Only a few years ago, scientists stumbled upon an electrical current of cosmic proportions.(...)",
        title="Universe's highest electric current found",
        url="https://www.newscientist.com/article/mg21028174-900-universes-highest-electric-current-found/",
        timestamp=datetime.datetime.now(datetime.timezone.utc),
        color=0x5CDBF0,
        footer=Footer("Science Department", "https://i.imgur.com/Bgsv04h.png"),
        image=Image("https://i.imgur.com/eis1Y0P.jpg"),
        thumbnail=Thumbnail("https://i.imgur.com/2A4k28x.jpg"),
        author=Author(
            "John Scientist",
            url="https://en.wikipedia.org/wiki/Albert_Einstein",
            icon_url="https://i.imgur.com/1JoHDw1.png",
        ),
        fields=[Field("1st Measurement", "Failed"), Field("2nd Measurement", "Succeeded")],
    )
    e2 = Embed(description="TOP SECRET - Do not distribute!")

    hook.execute(
        "Checkout this new report from the science department:",
        username="Bruce Wayne",
        avatar_url="https://i.imgur.com/thK8erv.png",
        embeds=[e1, e2],
        wait_for_response=True,
    )

.. image:: https://i.imgur.com/RoWBh2n.png
   :alt: Embeds

Handling rate limits
====================

dhooks-lite does not handle rate limits itself, but returns Discord's response,
so the caller can react to it. This example sends many messages
and waits whenever Discord reports a rate limit.

.. code-block:: python

    import logging
    from http import HTTPStatus
    from time import sleep

    from dhooks_lite import Webhook

    hook = Webhook(DISCORD_WEBHOOK_URL)
    max_runs = 20
    for x in range(max_runs):
        response = hook.execute(
            f"Hello, World! {x + 1} / {max_runs}", wait_for_response=True
        )
        if response.status_code == HTTPStatus.TOO_MANY_REQUESTS:
            retry_after = (response.content or {}).get("retry_after", 1)
            logging.warning("rate limited - retry after %s", retry_after)
            sleep(retry_after)
