import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Phone, Mail } from "lucide-react";

export default function RedlineExpediting() {
  return (
    <div className="min-h-screen bg-white text-gray-900 p-6">
      <header className="text-center py-10">
        <h1 className="text-5xl font-bold text-red-600">Redline Expediting</h1>
        <p className="text-lg italic text-gray-600 mt-2">Fast. Reliable. Redlined.</p>
      </header>

      <main className="max-w-4xl mx-auto space-y-10">
        <Card className="shadow-lg">
          <CardContent className="p-6">
            <h2 className="text-2xl font-semibold mb-4">Our Services</h2>
            <ul className="space-y-3">
              <li><strong>Standard Local Delivery:</strong> $60 flat – Within 15 miles</li>
              <li><strong>Extended Local Delivery:</strong> $2.50/mile after 15 miles</li>
              <li><strong>Rush Delivery (ASAP):</strong> +$25 surcharge</li>
              <li><strong>Wait Time:</strong> $1/min after 10 min</li>
              <li><strong>Tool Pickup & Return:</strong> $65 flat – Within 15 miles</li>
              <li><strong>Multi-Stop Jobsite Run:</strong> $75 + $10/stop</li>
              <li><strong>After-Hours/Weekend Delivery:</strong> +$40 surcharge</li>
              <li><strong>Heavy Load (150+ lbs):</strong> +$20</li>
              <li><strong>Scrap Disposal:</strong> $95 + dump fees</li>
              <li><strong>Trailer Hauling (You Supply):</strong> $125+</li>
            </ul>
          </CardContent>
        </Card>

        <Card className="shadow-lg">
          <CardContent className="p-6">
            <h2 className="text-2xl font-semibold mb-4">Contact</h2>
            <div className="flex items-center space-x-4 text-lg">
              <Phone className="text-red-600" />
              <span>(907) 244-4200</span>
            </div>
            <div className="flex items-center space-x-4 text-lg mt-2">
              <Mail className="text-red-600" />
              <span>ethanracette21@gmail.com</span>
            </div>
            <Button className="mt-6 bg-red-600 hover:bg-red-700 text-white">
              Book a Service
            </Button>
          </CardContent>
        </Card>
      </main>

      <footer className="text-center text-sm text-gray-500 mt-12">
        &copy; {new Date().getFullYear()} Redline Expediting. All rights reserved.
      </footer>
    </div>
  );
}
