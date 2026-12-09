
export default {
  async fetch(request, env) {
    const cors = {
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type"
    };

    const respond = (data, status = 200) =>
      new Response(JSON.stringify(data), {
        status,
        headers: {
          ...cors,
          "Content-Type": "application/json"
        }
      });

    if (request.method === "OPTIONS") {
      return new Response(null, {
        status: 204,
        headers: cors
      });
    }

    const url = new URL(request.url);

    if (request.method === "GET" && url.pathname === "/") {
      return respond({
        name: "RACIKAI",
        status: "Backend aktif",
        version: "1.0.0"
      });
    }

    if (request.method === "GET" && url.pathname === "/health") {
      return respond({
        success: true,
        status: "healthy"
      });
    }

    if (request.method === "POST" && url.pathname === "/api/chat") {
      try {
        const body = await request.json();

        if (!body.message || typeof body.message !== "string") {
          return respond({
            success: false,
            error: "Pesan tidak boleh kosong"
          }, 400);
        }

        return respond({
          success: true,
          system: "RACIKAI",
          reply: "Perintah berhasil diterima.",
          received: body.message
        });

      } catch {
        return respond({
          success: false,
          error: "Format permintaan tidak valid"
        }, 400);
      }
    }

    return respond({
      success: false,
      error: "Endpoint tidak ditemukan"
    }, 404);
  }
};
 
